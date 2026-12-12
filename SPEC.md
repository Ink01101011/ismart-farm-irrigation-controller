# Irrigation controller — contract `irrigation/0.1`

Status: specification only. No implementation exists yet. This module drives a **simulated** pump in the iSmartFarm web simulator; it does not control real devices.

All numbers in this document are simulator fixtures, not agronomic guidance.

## 1. Rules for the module

- Pure TypeScript. No system clock, randomness, network, file or device I/O, and no runtime dependencies.
- `step` never mutates its arguments and returns new objects.
- Same `params`, same initial state and same sequence of `(input, nowMs)` → identical sequence of results (deep-equal).
- Invariant: `result.output.pumpOn === result.nextState.pumpOn`.

## 2. Public API (`src/index.ts`)

```ts
export const CONTRACT_VERSION = "irrigation/0.1";

export type ReasonCode =
  | "SOIL_DRY"             // valid reading < onBelowPct → pump ON
  | "SOIL_WET"             // valid reading ≥ offAtOrAbovePct → pump OFF
  | "HOLD"                 // valid reading in the band → keep previous pumpOn
  | "SENSOR_MISSING"       // no value or no sample time → pump OFF
  | "SENSOR_OUT_OF_RANGE"  // value outside 0–100 → pump OFF
  | "SENSOR_STALE"         // sample older than staleAfterMs → pump OFF
  | "SENSOR_TIME_INVALID"  // sample time later than nowMs → pump OFF
  | "TIMEOUT_LATCHED";     // max run reached, or already latched → pump OFF

export interface Params {
  onBelowPct: number;      // fixture 30
  offAtOrAbovePct: number; // fixture 45
  maxRunMs: number;        // fixture 60_000
  staleAfterMs: number;    // set per scenario; tests use 5_000
}

export interface Input {
  soilMoisturePct: number | null; // percent, 0–100 inclusive
  sampledAtMs: number | null;     // simulated time of the reading
}

export interface Output {
  pumpOn: boolean;
}

export interface State {
  pumpOn: boolean;
  startedAtMs: number | null; // start of the current continuous run; null when OFF
  latched: boolean;           // true after a timeout, until reset
  lastTickMs: number | null;  // nowMs of the previous step
}

export interface StepResult {
  output: Output;
  nextState: State;
  reasonCode: ReasonCode;
}

export function initialState(): State; // { pumpOn: false, startedAtMs: null, latched: false, lastTickMs: null }
export function step(input: Input, state: State, nowMs: number, params: Params): StepResult;
export const manifest: ModuleManifest; // see §5
```

Thresholds and timings are **always** passed in as `params`. The module must not hard-code fixture values.

## 3. Validation (programmer errors → throw `RangeError`)

- `params`: all values finite; `0 ≤ onBelowPct < offAtOrAbovePct ≤ 100`; `maxRunMs > 0`; `staleAfterMs ≥ 0`.
- `nowMs` is finite and `nowMs ≥ state.lastTickMs` when `lastTickMs` is not null. Simulated time must not go backwards.

These are bugs in the caller. They are not sensor faults, so the module throws instead of returning a reason code.

## 4. Decision order

`step` evaluates the rules in this order and the **first match wins**. Every branch sets `nextState.lastTickMs = nowMs`.

| # | Condition | pumpOn | reasonCode | State change |
|---|---|---|---|---|
| 1 | `state.latched` | false | `TIMEOUT_LATCHED` | stays latched; `startedAtMs = null` |
| 2 | `soilMoisturePct` is null/undefined/NaN, or `sampledAtMs` is null/undefined/NaN | false | `SENSOR_MISSING` | `startedAtMs = null` |
| 3 | `soilMoisturePct < 0` or `> 100` (±Infinity included) | false | `SENSOR_OUT_OF_RANGE` | `startedAtMs = null` |
| 4 | `sampledAtMs > nowMs` | false | `SENSOR_TIME_INVALID` | `startedAtMs = null` |
| 5 | `nowMs - sampledAtMs > staleAfterMs` | false | `SENSOR_STALE` | `startedAtMs = null` |
| 6 | `state.pumpOn` and `nowMs - state.startedAtMs ≥ maxRunMs` | false | `TIMEOUT_LATCHED` | `latched = true`, `startedAtMs = null` |
| 7 | `soilMoisturePct < onBelowPct` | true | `SOIL_DRY` | `startedAtMs` kept if already ON, else `nowMs` |
| 8 | `soilMoisturePct ≥ offAtOrAbovePct` | false | `SOIL_WET` | `startedAtMs = null` |
| 9 | otherwise (`onBelowPct ≤ x < offAtOrAbovePct`) | `state.pumpOn` | `HOLD` | `startedAtMs` kept |

Consequences to keep in mind (intended for v0.1):

- **Boundaries:** `30` and `44.999` give HOLD. `29.999` is DRY and `45` is WET. A sample exactly `staleAfterMs` old is still fresh. The timeout fires at exactly `maxRunMs`.
- **HOLD counts toward the run:** a run that continues through HOLD ticks still times out.
- **A sensor fault ends the run:** the pump stops and `startedAtMs` is cleared. If the next valid reading is dry, a new run starts with a fresh `maxRunMs`. Intermittent faults can therefore extend total watering. Total-volume limits are out of scope for v0.1.
- **Fault beats timeout at the same tick:** the pump stops with the fault reason and does not latch.
- **Timeout beats wet at the same tick:** the pump stops with `TIMEOUT_LATCHED` and latches.
- **The timeout is checked only on ticks:** a run can exceed `maxRunMs` by up to one tick interval. The simulator's tick size controls this.
- **The latch reason repeats:** while latched, every tick returns `TIMEOUT_LATCHED`, whatever the input.

## 5. Manifest (for a generic engine)

The web engine must be able to wire and validate any module without module-specific code. `Input` and `Output` keys are the port names.

```ts
export const manifest = {
  moduleId: "irrigation-controller",
  contractVersion: "irrigation/0.1",
  entry: { step: "step", initialState: "initialState" },
  inputs: [
    { port: "soilMoisturePct", type: "number", nullable: true, unit: "percent", range: [0, 100] },
    { port: "sampledAtMs",     type: "number", nullable: true, unit: "ms" },
  ],
  outputs: [
    { port: "pumpOn", type: "boolean" },
  ],
  params: [
    { name: "onBelowPct",      type: "number", unit: "percent" },
    { name: "offAtOrAbovePct", type: "number", unit: "percent" },
    { name: "maxRunMs",        type: "number", unit: "ms" },
    { name: "staleAfterMs",    type: "number", unit: "ms" },
  ],
  reasonCodes: [
    "SOIL_DRY", "SOIL_WET", "HOLD",
    "SENSOR_MISSING", "SENSOR_OUT_OF_RANGE", "SENSOR_STALE", "SENSOR_TIME_INVALID",
    "TIMEOUT_LATCHED",
  ],
} as const;
```

A second module (for example `tank-level`) has its own `contractVersion` but the same manifest shape and the same `step(input, state, nowMs, params)` / `initialState()` signatures.

## 6. Reset

Reset is not an input. To reset, the simulator replaces the state with `initialState()`. This is the only way to clear `latched`. Because `lastTickMs` also resets, simulated time can restart from any value after a reset.

## 7. Source markers (`sourceRef`)

The web build links each reason to a line of the same commit that it bundled. To make that mapping reliable without guessing:

- In `src/index.ts`, place `// @reason <CODE>` on the line directly above the statement that returns that reason.
- Every code in `manifest.reasonCodes` must have **at least one** marker, and every marker must name a listed code. Rows 1 and 6 both use `TIMEOUT_LATCHED`, so a code may have more than one marker. The consumer links to the first one in file order.
- The consumer resolves markers from the pinned checkout. It fails the build if a code has no marker or a marker names an unknown code. It never invents line numbers.
- This repo's tests enforce the same rule by scanning the source file.

## 8. Scenario fixture format

Scenario files are shared by this repo's replay tests and the web simulator's Module Lab.

```json
{
  "id": "dry-then-wet",
  "description": "Soil starts dry, then becomes wet after watering",
  "params": { "onBelowPct": 30, "offAtOrAbovePct": 45, "maxRunMs": 60000, "staleAfterMs": 15000 },
  "tickMs": 1000,
  "durationMs": 20000,
  "samples": [
    { "atMs": 0,     "soilMoisturePct": 22 },
    { "atMs": 10000, "soilMoisturePct": 46 }
  ],
  "resetsAtMs": [],
  "expect": [
    { "atMs": 0,     "pumpOn": true,  "reasonCode": "SOIL_DRY" },
    { "atMs": 10000, "pumpOn": false, "reasonCode": "SOIL_WET" }
  ]
}
```

How a runner plays a scenario:

1. Ticks happen at `0, tickMs, 2·tickMs, …` up to and including `durationMs`. Start from `initialState()`.
2. If a tick time appears in `resetsAtMs`, the state becomes `initialState()` **before** that tick's step.
3. The input at a tick is the latest sample with `atMs ≤ tick`, given as `{ soilMoisturePct, sampledAtMs: sample.atMs }`. A sample may set `soilMoisturePct: null` to model a dropout. Before the first sample, the input is `{ null, null }`. The sensor holds its last sample, so staleness comes from gaps between samples.
4. `expect` lists checkpoints only. A tick without a checkpoint is not asserted, but it still runs and still changes the state.

Fixture scenarios live in `fixtures/scenarios/*.json`.

## 9. Required test matrix

Fixture params: `onBelowPct 30`, `offAtOrAbovePct 45`, `maxRunMs 60000`, `staleAfterMs 5000`. Unless a row says otherwise, the sample is fresh (`sampledAtMs = nowMs`). "ON(t)" means a state with `pumpOn: true` and `startedAtMs = t`.

| # | Prior state | Input / time | Expected pumpOn · reason | Also check |
|---|---|---|---|---|
| T1 | initial | 22 | ON · SOIL_DRY | `startedAtMs = nowMs` |
| T2 | initial | 29.999 | ON · SOIL_DRY | |
| T3 | initial | 30 | OFF · HOLD | |
| T4 | initial | 44.999 | OFF · HOLD | |
| T5 | ON(0), now 1000 | 30 | ON · HOLD | `startedAtMs` still 0 |
| T6 | ON(0), now 1000 | 45 | OFF · SOIL_WET | `startedAtMs = null` |
| T7 | initial | 0 / 100 | ON · SOIL_DRY / OFF · SOIL_WET | range is inclusive |
| T8 | initial | value null; NaN; `sampledAtMs` null | OFF · SENSOR_MISSING | |
| T9 | initial | -0.001; 100.001; Infinity | OFF · SENSOR_OUT_OF_RANGE | |
| T10 | initial | 22, sample age 5000 / 5001 | ON · SOIL_DRY / OFF · SENSOR_STALE | |
| T11 | initial | 22, `sampledAtMs = nowMs + 1` | OFF · SENSOR_TIME_INVALID | |
| T12 | ON(0), now 1000 | null | OFF · SENSOR_MISSING | not latched, `startedAtMs = null` |
| T13 | ON(0) | 22 at 59 999 / 22 at 60 000 | ON · SOIL_DRY / OFF · TIMEOUT_LATCHED | `latched = true` after 60 000 |
| T14 | ON(0) through HOLD ticks | 40 at 30 000, then 40 at 60 000 | ON · HOLD, then OFF · TIMEOUT_LATCHED | HOLD time counts |
| T15 | latched | 22; null | OFF · TIMEOUT_LATCHED | stays latched |
| T16 | ON(0), now 60 000 | 46 | OFF · TIMEOUT_LATCHED | timeout beats wet |
| T17 | ON(0), now 60 000 | stale 22 | OFF · SENSOR_STALE | fault beats timeout, not latched |
| T18 | latched → `initialState()` | 22 | ON · SOIL_DRY | reset clears the latch |
| T19 | `lastTickMs` 1000 | now 999 | throws `RangeError` | |
| T20 | — | params `on 45, off 45`; `maxRunMs 0`; NaN | throws `RangeError` | |
| T21 | any sequence | run twice | deep-equal results | arguments not mutated (freeze them in the test) |
| T22 | every result above | — | `output.pumpOn === nextState.pumpOn` | |
| T23 | source file | — | each reason code has ≥ 1 `@reason` marker; no unknown codes | §7 |
| T24 | `fixtures/scenarios/*.json` | replay | every `expect` checkpoint matches | §8 runner |

## 10. Repository layout and how consumers pin it

```
src/index.ts              entryPath: exports from §2 and §5
test/                     T1–T24 (dev-only scenario runner lives here)
fixtures/scenarios/       shared scenario JSON (§8)
package.json              "test" script; devDependencies only
```

- `npm test` must exit 0 at every commit that a consumer pins. CI runs it on every push.
- Consumers record `moduleId`, `repo`, full `commitSha`, `entryPath` and `contractVersion` in their lock file. Their build checks out that SHA, checks that `CONTRACT_VERSION` and `manifest.contractVersion` match the lock, and runs `npm test`. It then builds both the executable and the rendered source from that **one** checkout. Any mismatch fails the build. There is no fallback to `main`.

## Changelog

- **irrigation/0.1 (this revision):** thresholds move into `params`. Adds a closed `ReasonCode` set (including `HOLD` and `SENSOR_TIME_INVALID`), a single decision order, exact boundaries, `initialState()` reset semantics, `lastTickMs` with a monotonic-time check, the module manifest, `@reason` source markers, the scenario format and the T1–T24 test matrix.
- **Initial draft (6fff943):** prose contract with fixed 30/45/60 s fixtures.
