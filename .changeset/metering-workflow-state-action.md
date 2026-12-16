---
"@chainlink/chainlink-protos": patch
---

Add `METER_ACTION_STATE_UPDATE` to the `MeterAction` enum: a per-workflow state fact (emitted level 0 or 1 in the event ID) that maintains workflow state rows and gates count releases.
