# Irrigation controller v0.1

Status: specification only. This module is intended for simulated irrigation; it does not control real devices.

## Contract

Implement a pure TypeScript transition function: `step(input, state, nowMs)` returns `{ output, nextState, reasonCode }`. The input provides simulated soil moisture (percent) and sample time. State records prior pump intent, start time, and a timeout latch. Output contains `pumpOn`. Do not read the system clock, access the network, or perform device I/O. A replay with the same inputs and timestamps must return the same outputs.

## Initial simulation fixtures

- A valid reading below 30% starts the pump; at or above 45% it stops. Between these thresholds, retain the prior state.
- Missing, out-of-range, or stale samples stop the pump; return an explicit reason. Freshness limits are scenario parameters.
- After 60 simulated seconds of continuous operation, stop and latch off until an explicit simulator reset. A dry sample must not restart a latched run.
- Test initial state, the exact threshold boundaries, invalid and stale input, timeout and reset, and deterministic replay. These numbers are simulator fixtures, not agronomic guidance.

Consumers should build the executable and any rendered source from the same pinned repository commit.
