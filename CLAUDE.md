# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Team 3177B's VEX V5 robot code for the **VEX AI Push Back** season (2025-2026). The robot uses a Jetson Nano with an Intel RealSense D435 camera as a vision coprocessor; the V5 brain handles motion control, GPS, IMU, and odometry.

## Build & deploy

This is a VEXcode project (not PROS). There is **no host build** — `arm-none-eabi-c++` and the V5 SDK headers (`v5.h`, `v5_vcs.h`) are bundled with the **VEX VS Code extension**, not in this repo.

- Build/upload: open the folder in VS Code → click VEX V5 sidebar → Build / Download. Code installs to slot 1.
- The bundled `makefile` globs `src/*.cpp` and `custom/src/*.cpp` automatically — no edits needed when adding files.
- Do **not** attempt to compile locally with `g++` / `clang++`. It will fail looking for V5 SDK headers and that's expected, not a bug to fix.
- No tests, no linter — VEX firmware projects don't run on the host.

## Architecture

The project is **RW-Template** (Richard Wang / 1698V) with a `custom/` overlay for our changes, plus a thin AI integration layer.

### The `custom/` discipline

RW-Template's design: anything outside `custom/` is "the engine" (motion-control, PID, odometry, utils, vex.h glue). Anything inside `custom/include/` and `custom/src/` is editable; the rest is overwritten on template updates.

**Critical:** when adding new functionality, put new files in `custom/`. Don't edit core files even when a change seems trivial — it makes future template updates painful.

The makefile glob picks up new `custom/src/*.cpp` automatically, but the core's `vex.h` does **not** include any of our `custom/include/*.h` files. Our wrapper code includes its own headers explicitly.

### Hardware (`custom/src/robot-config.cpp`)

| Port | Device | Notes |
|---|---|---|
| 1, 2, 3 | Left drive (3× motor, 450 RPM blue) | All three reversed (`true`) |
| 11, 12, 13 | Right drive (3× motor, 450 RPM blue) | None reversed |
| 7 | Inertial sensor | Heading source |
| 8 | V5 GPS sensor | Absolute field position; reads field-perimeter strip |
| 20 | 2" rear vertical tracking wheel | Forward odom; `using_vertical_tracker = true` |
| /dev/serial1 | Jetson Nano (USB) | VAIC_25_26 CRC-32 protocol |

`distance_between_wheels = 12.3` is a **placeholder** — must be measured before driving. Same for the tracker offset values (currently 0.0).

### AI integration

The vendor protocol is from `VAIC_25_26/V5Example/ai_demo` (James Pearman / IFI, MIT). The vendor file is **`custom/{include,src}/ai_jetson.{h,cpp}`** — treat as a black box. The **only** modification from upstream is one extra `#include "../custom/include/ai_jetson.h"` at the top of `ai_jetson.cpp` because RW-Template's `vex.h` doesn't pull it in (the upstream VAIC project's `vex.h` does).

Our wrapper is **`custom/{include,src}/ai_perception.{h,cpp}`** in namespace `perception::`. Owns one `ai::jetson` instance and a 15 Hz `request_map()` polling thread (started from `runPreAutonomous()` via `perception::start()`). Public API:

- `latestRecord(AI_RECORD&)` — full snapshot (pose + detections list)
- `getDetection(int, DETECTION_OBJECT&)` — indexed access
- `findClosest(Object, DETECTION_OBJECT&)` — nearest detection of a class in field frame
- `frameCnt()` — for de-duping detections across loop ticks (gate state-machine transitions on this)
- `gpsPose()` — V5 GPS pose, returned in **inches/degrees** (constants `Pose.x_in`, `Pose.y_in`, `Pose.heading_deg`)
- `gpsConnected()` — reads `POS_GPS_CONNECTED` bit from the latest AI_RECORD
- `stats()` — link health (packets / errors / timeouts / connected)

The `Object` enum (`BlockBlue`, `BlockRed`) IDs must match `JetsonExample/labels.txt` order.

### Control flow

`src/main.cpp` registers competition callbacks:
- `pre_auton()` → `runPreAutonomous()` (calibrates IMU + GPS in parallel, starts odom thread, calls `perception::start()`)
- `autonomous()` → `runAutonomous()` (a switch on `auton_selected`; 1=`exampleAuton` (PID test), 2=`exampleAuton2` (odom test), 3=`pushBackAutonRed`, 4=`pushBackAutonBlue`)
- `usercontrol()` → `runDriver()` (tank drive on `ch3` / `ch2`)

All three live in `custom/src/user.cpp`. Adding an auton means: declare in `custom/include/autonomous.h`, define in `custom/src/autonomous.cpp`, add a case in `runAutonomous()`.

### Push Back state machine

Lives in **`custom/{include,src}/push_back_auton.{h,cpp}`** in namespace `pushback::`. State graph is `IDLE → SEARCH → APPROACH → COLLECT → SCORE → RETURN → SEARCH` with `DONE`/`ABORT` exits and per-state timeouts. Each state is a `static PBState doXxx(...)` function that returns the next state; the main loop in `runPushBackAuton()` dispatches on the current state at 50 Hz, resets per-state scratch on transition, and enforces a 14.5 s match-clock guard.

- All tunable numbers (alliance, goal coords, return-point coords, per-state timeouts, `detection_confirm_frames`, `approach_stop_distance_in`, `max_balls`) live in `pushback::PBConfig`. The two wrappers `pushBackAutonRed()` / `pushBackAutonBlue()` in `autonomous.cpp` build configs and call `runPushBackAuton(cfg)`.
- Detection acceptance is gated on **`perception::frameCnt()` change** plus a configurable streak of fresh frames — this is the lesson from `push-back-ai/BUGFIXES.md` issue #7 baked into the design.
- Intake and scorer entry points (`intakeIn`/`intakeOut`/`intakeStop`/`scorerArm`/`scorerFire`/`scorerStop`) are stubs in an anonymous namespace inside `push_back_auton.cpp` — they are intentionally empty until the corresponding motors are added to `robot-config.{h,cpp}`. The state machine is otherwise complete.
- Detailed kid-friendly walkthrough lives in `PUSH_BACK_AUTON.md`. Update both that file and this section when state-graph or config-field shapes change.

### Motion API (RW-Template, in `include/motor-control.h`)

`driveTo(distance, time_limit, exit?, max_output?)`, `turnToAngle(angle, time_limit, exit?, max_output?)`, `moveToPoint(x, y, dir, time_limit, exit?, max_output?, overturn?)`, `boomerang(x, y, dir, angle, dlead, time_limit, ...)`, plus `driveChassis(left%, right%)` and `stopChassis(brakeType)`. Distances are inches; angles are degrees in 0..360 (convention inherited from inertial sensor).

## Gotchas

- **Unit boundary:** AI_RECORD `mapLocation` is in **meters**. Odometry / motion is in **inches**. Convert at the boundary using `perception::METERS_TO_INCHES`. Skip the conversion and you're off by 39.37×.
- **GPS offset alignment is in two places.** The Jetson stores its offset in mm in `V5GPSOffset.json`; the V5 has its offset in inches in the `gps_sensor` constructor in `robot-config.cpp`. Both must describe the same physical sensor placement, in their respective units. Mismatch → Jetson's reported field coordinates and V5's GPS readings disagree, and `chaseBlueBall`-style routines miss.
- **USB is dedicated to Jetson.** Once the Jetson is plugged into `/dev/serial1`, `printf` to USB is not available for debug. Route logs to `Brain.Screen.printAt(...)` or `/dev/serial2` (controller cable).
- **The vendor `ai_jetson.cpp` parser runs its own high-priority RX thread**, started from `ai::jetson`'s constructor. Our `perception::start()` only spawns the polling thread. Don't construct multiple `ai::jetson` instances.
- **Detection counter races (lessons from `push-back-ai`):** if a state machine increments a counter every loop tick a detection is present, it false-triggers in milliseconds. Gate transitions on `perception::frameCnt()` change, not just "detection exists."
- **No `vector` / `algorithm` in vendor scope** — VEXcode std lib is partial. Stick to the includes already used (`cstring`, `cmath`).

## What's not done yet

- Push Back state machine is **structurally complete** (`pushback::runPushBackAuton`) but mechanism stubs (`intakeIn`/`scorerFire` etc. in `push_back_auton.cpp`) are no-ops until `intake_motor` and a scorer motor are declared in `robot-config.{h,cpp}` — and the current `COLLECT` confirmation is vision-only (ball "disappears from frame"); a limit switch or motor-current check is the next robustness improvement.
- Goal / return coordinates in `pushBackAutonRed()` / `pushBackAutonBlue()` are placeholders — must be replaced with values pulled from the Push Back game manual.
- No GPS + odometry sensor fusion. Simple weighted average (`0.7 * gps + 0.3 * odom`) is the next step; EKF only if needed.
- No VEXLink / `ai_robot_link` for the partner robot. VEX AI is a 2-robot alliance; this becomes mandatory before competition.
- `distance_between_wheels`, tracker offset values, and PID gains are template defaults — must be tuned on the real chassis (see `NEXT_STEPS.md`).
- No bench test on real hardware yet — code is unverified; `NEXT_STEPS.md` is the checklist for that.

## Reference repos (in `../reference/`)

- `RW-Template/` — pristine upstream; diff against this folder to see our changes
- `VAIC_25_26/` — official VEX AI 2025-26 stack; `V5Example/ai_demo/` is the canonical V5-side reference; `JetsonExample/` is the Python stack running on the Jetson
- `lemlib/` — odometry / PID / pure-pursuit reference (PROS-flavored, math is portable)
- `VEXAI-Exit-6A-24-25/` — real competition team's VEX AI codebase

The previous project at `../push-back-ai/` is retained for reference (especially `BUGFIXES.md` and `navigation.h`'s state machine). All new development happens here.

## Inclusive language

Per global rules, prefer `primary/replica`, `allowlist/denylist`, `clear day/blocked day` over the legacy alternatives in any new code or comments.
