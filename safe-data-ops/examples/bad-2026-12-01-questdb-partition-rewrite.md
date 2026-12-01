# Bad example: renaming 121 rows lost ~1.2M rows

Date: 2026-12-01. Table: QuestDB `PriceAdapter_depth10` (live depth10 feed from Bloomberg livehub, WAL, hourly partitions, Parquet format).

## Goal

A synthetic test burst had been written with real-looking labels `SHFE / au2701` (a real SHFE gold contract), 121 rows between 06:04:41 and 06:05:42 UTC. The goal was to relabel those rows `SYNTH / SYNTH1` so they would not look like real market data.

## What the agent did

1. Tried `UPDATE ... SET exchange='SYNTH', contract='SYNTH1' WHERE ...`. **QuestDB refused it because the partition was Parquet.**
2. Switched to a drop + rewrite of the whole `2026-12-01T06` hour:
   - stopped livehub
   - `CREATE TABLE _fix_synth_d10 AS (SELECT ... CASE WHEN <synthetic rows> THEN 'SYNTH' ...) ... WAL`
   - "verified" by **printing** counts
   - `ALTER TABLE PriceAdapter_depth10 DROP PARTITION LIST '2026-12-01T06'`
   - `INSERT INTO PriceAdapter_depth10 SELECT * FROM _fix_synth_d10`
   - `DROP TABLE _fix_synth_d10`
   - restarted livehub
3. The script used `set -euo pipefail` and `curl -sS` with **no** `--fail`.

## What happened

- The copy table held only **1,000,000 rows** when it was read, which covered data up to 06:12:57. The real hour had about 2.2M rows.
- The script did not stop. It dropped the original partition, inserted the 1M rows, then dropped the copy.
- **06:12:57–06:28:42 UTC was lost (~1.2M rows of depth10).** 06:28–06:30 is also missing because livehub was stopped.
- Recovery failed. Disk held only the new partition version, with no old version and no old WAL segments. There was no snapshot and no second sink. Depth10 history cannot be refetched from Bloomberg.
- The 121 rows were renamed correctly. The fix worked; the method was the problem.

## Why exactly 1,000,000 rows

1,000,000 is QuestDB's default insert/CTAS batch size. Two likely causes, and the lesson is the same for both:

- **WAL lag (most likely):** the copy is a WAL table, so CTAS writes it in batches of 1M and applies them **asynchronously**. When the next statements ran, only the first batch was applied, so `SELECT *` saw 1M rows. Then `DROP TABLE` threw away the rest.
- **A row cap on the HTTP `/exec` path:** the copy stopped at 1M and the error or truncation was not caught.

Either way, **nothing checked that copy == source before the drop.**

## Root causes (the real ones)

| # | Mistake | Rule broken |
|---|---|---|
| 1 | Chose drop + rewrite of a whole hour (~2.2M rows) to change 121 rows | Smallest reversible change first |
| 2 | Did not ask the user before `DROP PARTITION` | Ask before destroying |
| 3 | No backup of the partition dir before dropping | Back up first |
| 4 | Printed the counts but did not compare them in code | A printed count is not a check |
| 5 | `curl` without `--fail-with-body`, so `set -e` could not catch SQL errors | Fail loud |
| 6 | Read the WAL copy table without waiting for it to be applied | Wait for async writes |
| 7 | Rewrote the **active** partition (06 UTC was the current hour) | Never touch the active partition |
| 8 | No `trap` to restart writers if the script died | Writers always come back |

Any one of #2, #3 or #4 would have turned this into "aborted, nothing lost".

## The correct way

Relabel in place, in a reversible way, after the hour is closed, with a backup:

```bash
set -euo pipefail
# source the guard snippet from SKILL.md (q, count, wal_settled, assert_same)

T=PriceAdapter_depth10
P='2026-12-01T06'
WIN="recv_ts >= '2026-12-01T06:04:41.000000000Z' AND recv_ts <= '2026-12-01T06:05:42.000000000Z'"
KEY="exchange = 'SHFE' AND contract = 'au2701'"

# 0. wait until writers are in the 07 partition (after 15:00 HKT)

# 1. dry run
n=$(count "SELECT count() FROM $T WHERE $KEY AND $WIN")
assert_same 121 "$n"
total=$(count "SELECT count() FROM $T WHERE recv_ts IN '$P'")

# 2. backup the partition dir, then check it
cp -a /path/to/db/$T~*/$P.* .recovery/$T-$P-$(date -u +%H%M%SZ)/

# 3. show the user the checklist, get a yes

# 4. reversible change: Parquet -> native, UPDATE, native -> Parquet
q "ALTER TABLE $T CONVERT PARTITION TO NATIVE LIST '$P'"
wal_settled "$T"
q "UPDATE $T SET exchange = 'SYNTH', contract = 'SYNTH1' WHERE $KEY AND $WIN"
wal_settled "$T"

# 5. verify in code
assert_same 0     "$(count "SELECT count() FROM $T WHERE $KEY AND $WIN")"
assert_same 121   "$(count "SELECT count() FROM $T WHERE exchange = 'SYNTH' AND contract = 'SYNTH1' AND $WIN")"
assert_same "$total" "$(count "SELECT count() FROM $T WHERE recv_ts IN '$P'")"

q "ALTER TABLE $T CONVERT PARTITION TO PARQUET LIST '$P'"
wal_settled "$T"
assert_same "$total" "$(count "SELECT count() FROM $T WHERE recv_ts IN '$P'")"
```

Nothing is deleted here. Worst case: the UPDATE fails, the script stops, and the data is unchanged and still backed up.

## If drop + rewrite is truly the only option

- Back up the partition dir first.
- Build the copy as a non-WAL table, or call `wal_settled` on it.
- `assert_same` the row count **and** the min/max `recv_ts` of source vs copy.
- Show the checklist and get a yes.
- `INSERT` with an explicit column list, not `SELECT *`.
- `assert_same` the main table count after the insert, before dropping the copy.
- `trap` the writer restart.
