# ADR-0004: ACC activation and set speed over CAN

- Status: Proposed
- Date: 2026-12-11
- Supersedes: none
- Related: ADR-0001 (test level and SUT boundary), ADR-0002 (SUT process model)

## Context

TC-ACC-001/002/003 all require the bench to activate ACC and set the driver set
speed. Neither has a CAN representation today. The ACC stub is unconditionally
active with no set speed, so the test cases cannot be executed as written.

ADR-0002 makes CAN the only interface of the SUT, so the driver's input must
reach the ACC over the bus.

## Decision

### Ownership

The ACC owns the driver set speed, the selected time gap and its own state. No
other node computes or stores them.

### Driver input

A simulated node, the instrument cluster in this generic example, publishes the
state of the driver's ACC buttons periodically over CAN:

- Off
- Set
- Plus (increase set speed)
- Minus (decrease set speed)
- Resume (return to the last set speed)
- Gap (change the time gap to the vehicle ahead)

Each button is sent as a **level**: 1 while pressed, 0 while released.

### ACC behaviour

The ACC acts only on the **rising edge** of a button (0 → 1). Releasing a button
does nothing. Holding a button does nothing beyond the first edge.

The ACC acts on a rising edge only if that button is the **only one pressed**
(at level 1) in that frame. If two or more buttons are at level 1 at the same
time, whether their edges coincide or one was already held, no button has
priority and the ACC keeps its current state and set speed. On the button
layout, a legitimate press of two buttons at once makes no sense, so it is
treated as invalid input. The one exception is **Off**: it
always switches the ACC off, whatever else is pressed. An ambiguous input changes
nothing, and Off always leads to the safe state.

### States

The states are the four `AccState` values already defined in `bench.dbc`.

| State | Meaning | Reached by |
|---|---|---|
| `INACTIVE` | The function is not enabled on this vehicle, even though the ECU is fitted (variant coding) | Configuration only, set manually for now. No button or driver action leads here |
| `STANDBY` | Function available but not controlling. Last set speed is kept | Off or brake pedal, from `ACTIVE` |
| `ACTIVE` | Function controlling the vehicle | Set (takes a new set speed) or Resume (returns to the last set speed), from `STANDBY` |
| `FAULT` | Not addressed by this ADR | — |

Off and the brake pedal have the same effect: both move the ACC from `ACTIVE`
to `STANDBY`, and the last set speed is kept so Resume can return to it.

### ACC output

The ACC publishes its state, its set speed and the selected time gap in a **new
message, `ACC_STATE`**,
so the cluster can display them and the bench can observe and verify them.

`AccState` also **stays in `ACC_REQUEST`**. It qualifies the acceleration
request: when the ACC is not active, the receiving actuators must ignore the
request, whatever value it carries. The command and its validity travel in the
same frame, so the actuators never act on a request without knowing whether the
ACC is active.

## Alternatives considered

| Option | Why not chosen |
|---|---|
| Extend the existing `ACC_REQUEST` with set speed | Different purpose and consumer. `ACC_REQUEST` is the control command to the actuators (powertrain and brakes, represented by the plant in this bench). `ACC_STATE` is information for the driver, shown on the instrument cluster. Keeping them apart keeps the control message about control only |
| Cluster computes the set speed and sends the value | The ACC owns the data; the cluster only forwards the driver's intent and displays the result |
| Button panel wired directly to the ACC | Violates ADR-0002: the ACC talks over CAN only |
| Buttons sent as a one-cycle pulse | If that single frame is lost, the driver pressed and nothing happened. A level is repeated every period, so one lost frame costs nothing |
| Dedicated On button | Not needed. Set and Resume already activate the ACC from `STANDBY`, and `INACTIVE` is a configuration, not a driver choice |
| Act on any state change | The release would count as a second press |
| Long press (e.g. hold Plus for 3 s) repeats or accelerates the change | Not needed now. A stuck button must not change the set speed without control. If added later, it needs its own requirement and a boundary test (2.9 s: no action; 3.1 s: action) |

## Consequences

### Benefits

- TC-ACC-001/002/003 become executable as written once implemented.
- Robust to a lost frame: the next frame repeats the button state.
- A stuck button cannot drive the set speed up or down.
- The cluster stays a thin node, so it can be replaced by a real one without
  changing the ACC.

### Costs

- The ACC needs edge detection and must remember the previous button state.
- A button stuck at level 1 blocks every other button except Off. Safe, but the
  driver loses Set, Plus, Minus and Resume until it is released.
- A new message and a new simulated node (the cluster) on the bus.
- The bench must observe set speed and state from the bus to verify the test
  cases.
- REQ-ACC-001 and TC-ACC-001/002/003 assume a fixed 1.0 s time gap. With a Gap
  button they must be revised to refer to the selected gap.

## Open points

- Message layout: name, CAN ID, period, signal positions, rolling counter.
- Set speed step per Plus/Minus press, and its minimum and maximum.
- Resume when no set speed has been stored yet.
- How the brake pedal state reaches the ACC over CAN (new signal and sender).
- Transitions into and out of `FAULT`.
- Gap button: available gap values, the order they cycle through, the default
  after start-up, and whether it works in `STANDBY` as well as `ACTIVE`.
- In production vehicles steering-wheel buttons often reach the bus via LIN and
  a column module. Not modelled here; the cluster stands in for that path.

## Follow-ups

- Add a requirement for button handling (edge detection, stuck-button safety)
  and a test case that verifies it.
- Remove the "Known debt" note from the README once implemented.
