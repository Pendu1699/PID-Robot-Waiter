# AGENTS.md

Guidance for AI coding agents (Claude Code, Codex, Copilot, etc.) working in this repo.
Read this first, then the doc that matches the task.

## What this project is

A robot waiter for a mock restaurant (UQ study room demo). Customers order from a phone,
the chef presses **Ready**, and the robot follows a black-tape path to the pickup shelf,
picks up the plate with a 5-DOF arm, keeps it level with an IMU + PID wrist, and delivers it
to the table.

Team: Angad Singh (@Pendu1699), Aditya Lolam (@adi2098). Student project, summer 2026–27.
Budget-conscious; parts are bought from AU suppliers (Core Electronics, Jaycar, Altronics,
AliExpress).

## Current focus

**Phase 1: the mecanum drive base ("the body").** The arm, app and ML come later.
When a question is ambiguous, assume it is about the base unless it says otherwise.

Roadmap (from README): base → tape-graph navigation (IR array + NFC nodes) → ordering app
(FastAPI) → arm + levelling → camera/YOLO → full demo.

## Architecture in one paragraph

Raspberry Pi 4 (8 GB, already owned) does high-level work: route planning, the WebSocket link
to the backend, arm kinematics, ML. An ESP32 runs every time-critical loop at a fixed rate:
wheel speed PID from encoders, line-following PID, wrist levelling PID. They talk over
USB serial with a plain-text, newline-terminated protocol (`docs/serial-protocol.md`).
Never put a control loop on the Pi.

## Repo map

| Path | Contents |
|---|---|
| `firmware/` | PlatformIO project for the ESP32 (`env:esp32dev`, Arduino framework). `src/main.cpp` is currently the **wrist levelling bench test** with a stubbed IMU. `lib/PID/PID.h` is the shared PID class (derivative on measurement, clamping, anti-windup); reuse it for wheel and line PIDs. |
| `pi/` | Python on the Pi. `waiter/serial_link.py` is the serial client. |
| `server/`, `ml/` | Plans only (README). |
| `docs/system-plan.md` | Ordering flow, tape-graph navigation, ML plan, data model. |
| `docs/design-notes.md` | Key decisions, arm torque calcs, tipping/stability, levelling PID notes, open questions. |
| `docs/parts-list.md` | Draft BOM. Keep it in sync when parts are chosen or bought. |
| `docs/serial-protocol.md` | Pi ↔ ESP32 commands (`V`, `J`, `L`, `K`, `H`, `S`) and telemetry (`T ...`). |
| `hardware/` | Power distribution plan. |
| `cad/` | SolidWorks files (`.SLDPRT`); convention is one folder per subassembly with STL exports. |

## Design constraints to respect

- Payload: one plate ≤ 1 kg at ~800–900 mm serving height.
- Base footprint ≥ 400 × 400 mm, total mass target ≥ 10 kg, heavy stuff (battery, motors) low.
  This is a tipping requirement, not a nicety (see design-notes.md).
- Limit base acceleration in software, more strictly when the arm is extended.
- Safety: a latching E-stop must cut power to **all** motors; drive firmware stops the base
  if no command arrives for 250 ms; `S` and E-stop override every motion command.
- Common ground between all logic and power rails.
- PETG/ABS for printed parts near motors, not PLA.
- Wi-Fi: own router/hotspot, not eduroam.

## Open decisions (don't silently decide these; flag them)

Listed in `docs/design-notes.md` → Open questions. Notably: 12 V vs 24 V system, NFC vs
ArUco node IDs, WebSocket vs MQTT, carry-only vs pick-and-place, fixed vs telescoping mast.

## Working conventions

- Firmware: build with `cd firmware && pio run`; flash with `pio run -t upload`; monitor at 115200.
- Keep the serial protocol human-typeable. When adding a command, update
  `docs/serial-protocol.md` in the same change and make `pi/waiter/serial_link.py` match.
- Pin assignments live as `constexpr` at the top of the firmware file; keep a pin table
  in `hardware/README.md` once the base is wired. The ESP32 devkit is short on GPIO
  (4 motors × PWM/DIR + 4 encoders × 2 + line sensor + I²C), so check the pin budget before
  adding peripherals.
- Docs are short, plain English, tables over prose, Australian spelling (e.g. "levelling", "aluminium").
- Datasets and large binaries stay out of the repo.
- Branches + PRs into `main`; don't push straight to `main` without the user asking.
