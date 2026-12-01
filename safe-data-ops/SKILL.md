---
name: "safe-data-ops"
description: "Use before any destructive data change (DROP, DELETE, TRUNCATE, UPDATE, partition swap, CTAS rewrite, rm of data files): backup, verify by code, ask first."
---

# Safe data ops

The rule: **data loss must be impossible by construction, not avoided by luck.**
The worst result of any script you write must be "aborted, nothing changed".

Real case: [`examples/bad-2026-12-01-questdb-partition-rewrite.md`](examples/bad-2026-12-01-questdb-partition-rewrite.md).
An agent lost ~1.2M rows of live depth10 data while trying to rename 121 rows. Read it before you write a rewrite script.

## Hard rules

1. **Ask before destroying.** Before any DROP / DELETE / TRUNCATE / DETACH / partition swap / `rm` on data, stop and show the user the checklist below, then wait for an explicit yes. A yes covers that exact plan only.
2. **Use the smallest reversible change first.** Relabel with UPDATE instead of rewriting. If UPDATE is blocked (e.g. a QuestDB Parquet partition), look for a reversible path such as `CONVERT PARTITION TO NATIVE` → UPDATE → `CONVERT PARTITION TO PARQUET`. Drop + rewrite is the last resort, and rule 1 applies.
3. **Back up first, then check the backup.** `cp -a` the partition or table dir to `.recovery/<table>-<utc-ts>/` and check that it exists and its size makes sense. No backup = no destructive step.
4. **Dry run first.** Run `SELECT count()` with the exact same WHERE before any UPDATE or DELETE. Keep the scope as small as possible: exact keys and exact time window.
5. **Fail loud.** Every script starts with `set -euo pipefail`. Every HTTP SQL call uses `curl --fail-with-body` and also aborts if the JSON contains `"error"`. Without these, `set -e` will not stop on a SQL error, because curl exits 0 on an HTTP 400.
6. **Copy → check in code → only then drop.** Before dropping the original, compare row counts (equal and > 0) and min/max timestamps in code. On a mismatch, `exit 1`. **A count that is only printed is not a check.**
7. **Wait for async writes to finish.** For WAL tables, wait until `wal_tables()` shows `writerTxn = sequencerTxn` and `suspended = false` before you count or read back. A CTAS or INSERT that returned OK may not be fully applied yet.
8. **Never touch the active partition.** Wait until writers have moved on to the next partition. If you must stop writers, use `trap '<restart cmd>' EXIT` so they always come back.
9. **When something goes wrong, freeze.** Do not try to fix it with more writes. Stop, copy whatever is on disk (old partition versions, WAL segments, `_txn`, `_meta`) to `.recovery/`, then report to the user.
10. **Report numbers.** After the change, report rows before / after / changed, and anything unexpected.

## Checklist to show the user before a destructive step

- **What:** the exact statements
- **Scope:** table, partition or time window, keys
- **Rows affected (dry run):** N
- **Backup:** path and size
- **Rollback:** how to restore from the backup
- **Writers:** stopped? Is the active partition avoided?

## Guard snippet (QuestDB over HTTP)

```bash
set -euo pipefail
QDB='http://127.0.0.1:9000'

q() {  # run SQL, die on any error
  local out
  out=$(curl -sS --fail-with-body -G "$QDB/exec" --data-urlencode "query=$1") \
    || { echo "SQL FAILED: $out" >&2; exit 1; }
  if echo "$out" | grep -q '"error"'; then echo "SQL ERROR: $out" >&2; exit 1; fi
  echo "$out"
}
count() { q "$1" | jq '.dataset[0][0]'; }

wal_settled() {  # $1 = table name; wait until all WAL txns are applied
  for _ in $(seq 1 120); do
    r=$(q "SELECT suspended, writerTxn = sequencerTxn FROM wal_tables() WHERE name = '$1'" | jq -c '.dataset[0]')
    [ "$r" = '[false,true]' ] && return 0
    sleep 1
  done
  echo "WAL for $1 not settled" >&2; exit 1
}

assert_same() {  # $1 = expected, $2 = actual
  if [ "$1" -gt 0 ] && [ "$1" = "$2" ]; then return 0; fi
  echo "MISMATCH expected=$1 actual=$2, abort" >&2; exit 1
}
```

Usage:

```bash
src=$(count "SELECT count() FROM t WHERE ts IN '2026-12-01T06'")
# ... make the copy ...
wal_settled _copy
assert_same "$src" "$(count "SELECT count() FROM _copy")"
# only now: show the checklist, get a yes, then drop
```
