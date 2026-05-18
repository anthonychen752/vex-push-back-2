# Push Back Auton — How It Works

This is the autonomous "brain" for our VEX AI Push Back robot. It runs during the **15-second autonomous period** of a match. Read this top-to-bottom before you change anything.

## What it does, in plain English

When the autonomous period starts, the robot:

1. **Looks around** with the Jetson camera until it sees a ball of our alliance color.
2. **Drives toward that ball** while the camera keeps tracking it.
3. **Picks up the ball** with the intake.
4. **Drives to our goal** and scores.
5. **Goes back** to the middle of the field to look for more balls.
6. Repeats until time runs out or we've scored as many balls as the config says.

If anything gets stuck — the camera loses the ball, the robot can't reach the goal — there is a **timeout** that brings us back to the search step instead of letting the robot freeze.

## What is a state machine?

A "state machine" is the official name for **a robot that can only be doing one thing at a time, and has clear rules for switching from one thing to the next.**

In our code each "thing" is called a **state** and we have eight of them:

| State | What we do | Where we go next |
|---|---|---|
| `IDLE` | Just started, haven't done anything | -> `SEARCH` |
| `SEARCH` | Spin and look for a ball | sees ball -> `APPROACH`; timeout -> `DONE` |
| `APPROACH` | Drive toward the ball | close enough -> `COLLECT`; lost ball -> `SEARCH`; timeout -> `SEARCH` |
| `COLLECT` | Spin intake; confirm pickup | pickup confirmed -> `SCORE`; timeout -> `SCORE` |
| `SCORE` | Drive to goal and fire | scored -> `RETURN` (or `DONE` if quota hit); timeout -> `ABORT` |
| `RETURN` | Drive back to search area | always -> `SEARCH` |
| `DONE` | Finished cleanly (quota or time) | stops |
| `ABORT` | Something is broken; stop safely | stops |

A picture is easier:

```
        +-----------+
        |   IDLE    | (we start here for one tick)
        +-----------+
              |
              v
        +-----------+ <----------------+
        |  SEARCH   |                  |
        +-----------+                  |
       sees | ball   timeout/lost     |
            v                          |
        +-----------+ -- lost ball -->-+
        | APPROACH  |                  |
        +-----------+                  |
       close| enough                   |
            v                          |
        +-----------+                  |
        |  COLLECT  |                  |
        +-----------+                  |
       picked|  up                     |
             v                         |
        +-----------+                  |
        |   SCORE   |                  |
        +-----------+                  |
             |                         |
        more balls?                    |
             |                         |
            yes                        |
             v                         |
        +-----------+ -----------------+
        |  RETURN   |
        +-----------+
             |
            no
             v
        +-----------+
        |   DONE    |
        +-----------+
```

## Files involved

| File | What lives there |
|---|---|
| `custom/include/push_back_auton.h` | The shapes: enums (`Alliance`, `PBState`), the config (`PBConfig`), and the entry function `runPushBackAuton()`. |
| `custom/src/push_back_auton.cpp` | The state machine code itself: one function per state, plus the main loop. |
| `custom/src/autonomous.cpp` | `pushBackAutonRed()` and `pushBackAutonBlue()` — small wrappers that build a config and call the state machine. |
| `custom/src/user.cpp` | The `runAutonomous()` switch picks which auton to run by number: `3 = red`, `4 = blue`. |
| `custom/include/ai_perception.h` | The camera helper functions the state machine uses (`findClosest`, `gpsPose`, `frameCnt`). |
| `include/motor-control.h` | RW-Template's motion functions (`moveToPoint`, `driveTo`, `turnToAngle`, `driveChassis`, `stopChassis`). |

## How to run it

1. Open the project in VS Code with the VEX V5 extension.
2. In `custom/src/user.cpp`, change `auton_selected`:
   - `1` = simple PID test (drive a square)
   - `2` = simple odometry test (drive to points)
   - `3` = Push Back, **red alliance**
   - `4` = Push Back, **blue alliance**
3. Click **Build** then **Download** in the VEX sidebar.
4. Plug in the controller, enable the brain, run autonomous.

> **Always test 1 and 2 first** on a new robot. They prove that the motors, IMU, GPS, and odometry work *before* you trust them with vision-driven driving.

## How to tune for your match

All the numbers you might want to change live in `PBConfig` (see `push_back_auton.h`). The two wrappers in `autonomous.cpp` set up Red and Blue configs.

### Coordinates (most important)

Look these up in the **VEX Push Back game manual** for your season:

```cpp
cfg.goal_x_in     =  0.0;   // x of OUR goal, in field inches
cfg.goal_y_in     = -54.0;  // y of OUR goal
cfg.return_x_in   =  0.0;   // where to go to look for more balls
cfg.return_y_in   =  0.0;
```

The field origin is the center, +X is right, +Y is forward when you stand at the **red driver station**. You can verify on the brain screen by showing `gps_sensor.xPosition()` / `yPosition()`.

### Timeouts

If your robot gets to a state and bails out before it does anything useful, the timeout is too short. If it's stuck doing the same thing forever, it's too long. Suggested starting values are already in `makeBaseConfig()`.

### Detection confirmation

```cpp
cfg.detection_confirm_frames = 3;
```

The Jetson camera reports detections at about 10 frames per second. The state machine waits for **3 fresh frames in a row** showing a ball before it trusts what it sees. Increase this if the camera shows false positives. Decrease it if the robot is too slow to react.

> **Important:** the gating is on the **frame counter**, not the wall clock. If the camera is lagging, we don't accidentally count the same frame multiple times. (See `BUGFIXES.md` issue #7 in the old `push-back-ai/` project for the bug we are protecting against.)

### Approach stop distance

```cpp
cfg.approach_stop_distance_in = 6.0;
```

How close (inches) we get to a ball before switching from "drive toward it" to "spin intake and grab it". Tune so the intake actually scoops the ball instead of pushing it away.

## How to add a new state

Say you want to add a `LIFT_HOOD` state between `COLLECT` and `SCORE`:

1. Add `LIFT_HOOD` to the `PBState` enum in `push_back_auton.h`.
2. Add a row to `stateName()` in `push_back_auton.cpp` so the brain screen shows the right label.
3. Write a `static PBState doLiftHood(...)` function next to the others. Use the same shape as `doCollect`:
   - check the timeout first
   - do the work
   - return the next state when the work is done
4. Add a `case PBState::LIFT_HOOD: next = doLiftHood(...);` to the main `switch` in `runPushBackAuton`.
5. Change `doCollect` to return `LIFT_HOOD` instead of `SCORE`.
6. Update this document and the diagram at the top.

## Troubleshooting

| Symptom | Likely cause | What to try |
|---|---|---|
| Robot spins forever in `SEARCH` | Jetson not connected / no balls visible | Check `perception::stats().connected` on brain screen; verify USB cable; tilt camera to see field |
| Robot drives at the wrong color | `cfg.alliance` is wrong, or the `Object` enum IDs don't match the model | Verify `BlockBlue=0`, `BlockRed=1` in `ai_perception.h` matches `JetsonExample/labels.txt` |
| Drives past the ball during `APPROACH` | `approach_stop_distance_in` too small or motion gains too aggressive | Increase stop distance to 8-10; lower `max_output` arg in `moveToPoint` |
| Goes to `SCORE` empty-handed | Vision-only confirmation timed out | Wire up an intake-current or limit switch; replace the placeholder bodies in `intakeIn()`/`intakeOut()` |
| Misses goal in `SCORE` | Wrong `goal_x_in` / `goal_y_in` | Check field-frame coordinates; remember +X is right from red driver station |
| Bails to `ABORT` immediately | `score_timeout_ms` too short, or motion fails | Increase timeout; verify GPS is connected (`perception::gpsConnected()`) |
| Robot drifts during `RETURN` | Odometry not calibrated, IMU not finished | Confirm `runPreAutonomous` waits for `inertial_sensor.isCalibrating()` |

## What's still TODO

The state machine is **complete in structure** but has a few placeholders that depend on hardware that isn't wired yet:

- `intakeIn()`, `intakeOut()`, `intakeStop()` are empty stubs. Add an `intake_motor` to `robot-config.{h,cpp}` and fill in the bodies.
- `scorerArm()`, `scorerFire()`, `scorerStop()` are empty stubs. Same plan, for whatever scoring mechanism we end up with (flywheel, hood, pusher).
- `COLLECT` confirms pickup with vision only ("the ball disappeared from frame"). Adding a limit switch or an intake-current check will make this much more reliable.
- Goal coordinates are placeholders. Pull the real values from the Push Back game manual.

Once those are filled in the same state machine drives the real robot end-to-end.
