# Session log

Each row the phone appends to the local log is one sample plus the angler's label for it. This is version 1 of the row. A later reader should refuse a row whose version it does not understand, the same way a later phone refuses firmware it does not understand (see [ARCHITECTURE.md](ARCHITECTURE.md)).

| Field | Type | Meaning |
| --- | --- | --- |
| `version` | number | Schema version of this row. Always `1` for now. |
| `millis` | number | Milliseconds since the session started. |
| `temp` | number or `null` | Water temperature as reported by the sensor, or `null` when it did not report. |
| `depth` | number or `null` | Depth as reported by the sensor, or `null` when it did not report. |
| `light` | number or `null` | Ambient light as reported by the sensor, or `null` when it did not report. |
| `catch` | boolean | `true` only when the angler marked a catch. Never inferred or estimated. |

A sensor that did not report is recorded as `null`, never as `0`. A zero would look like a real temperature or a real depth, and downstream code must not treat it as one.

`catch` is the angler's label alone. A strike candidate from motion is not a catch until the angler confirms it, and the lure does not decide that a fish was caught.

```json
{
  "version": 1,
  "millis": 124000,
  "temp": 18.5,
  "depth": null,
  "light": 42,
  "catch": false
}
```

In this example the depth sensor did not report, so `depth` is `null`; the temperature and light sensors did report. `catch` is `false` because the angler did not mark a catch for this row.
