# EIP-4788 Beacon Roots Ring Buffer Calculator

Compute which beacon-root slot a block timestamp maps to and how long it stays queryable.

Computes EIP-4788 beacon-roots ring buffer placement: index = timestamp % 8191, timestamp stored at storage slot index and the parent beacon root at slot index + 8191 in contract 0x000F3df6D732807Ef1319fB7B8bB8522d0Beac02. Given a parent timestamp it reports whether it is still queryable (within 8191 slots at 12 seconds each) and the seconds until overwritten.

Single-file offline Python (standard library only), with a built-in `--self-test`. No network calls.

## Sample output

```
$ python3 eip4788_roots.py --timestamp 1700000000 --parent-timestamp 1699999988
{
  "timestamp": 1700000000,
  "index": 7096,
  "timestamp_storage_slot": 7096,
  "root_storage_slot": 15287,
  "contract": "0x000F3df6D732807Ef1319fB7B8bB8522d0Beac02",
  "parent_timestamp": 1699999988,
  "queryable": true,
  "seconds_until_overwritten": 98280
}
```

## Limits

Slot arithmetic only, assuming 12-second slots for the queryable window; it does not query the beacon-roots contract or verify roots.

## Get it

- **Payhip:** https://payhip.com/b/scgna ($8)

This repository is documentation only — it contains no source code. The tool itself is the paid download at the Payhip link above.
