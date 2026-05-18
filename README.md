# Team 3177B — VEX AI Push Back

Hi! This is the robot code for **Team 3177B**, competing in the **VEX AI Push Back** season (2025-2026). It runs on a VEX V5 brain and uses a Jetson Nano with a depth camera to "see" the field.

This README is written so a kid (or a parent helping a kid) can:

1. Understand what the robot is doing.
2. Set up the tools to build and upload the code.
3. Tune it for your real robot.
4. Know where to look when something breaks.

---

## What this robot does

The field is 3.6 m × 3.6 m. The center of the field is `(0, 0)`. There are blocks (red and blue) that we need to pick up and push into a Long Goal on the side wall.

The robot has two "brains":

```
┌─────────────────────────────────────┐
│  Jetson Nano (the smart camera)    │
│  - RealSense depth camera          │
│  - Runs YOLO26 to find blocks      │
│  - Sends a list of objects         │
│    over USB once per ~67 ms        │
└──────────────┬──────────────────────┘
               │ USB cable
               ▼
┌─────────────────────────────────────┐
│  V5 Brain (this code!)             │
│  - Drives the wheels               │
│  - Reads the V5 GPS sensor         │
│  - Reads the inertial sensor       │
│  - Reads the tracking wheel        │
│  - Decides where to go next         │
└─────────────────────────────────────┘
```

The Jetson tells the V5 brain: *"There's a red block at field position (1.2 m, 0.3 m) and I'm 80% sure."*
The V5 brain combines that with its own GPS reading and decides what to do.

---

## Hardware on the robot

| Port | Device | What it does |
|------|--------|--------------|
| 1, 2, 3 | Left drive motors (3×, 450 RPM blue) | Spin the left wheels |
| 11, 12, 13 | Right drive motors (3×, 450 RPM blue) | Spin the right wheels |
| 7 | Inertial sensor (IMU) | Tells us which way is "forward" |
| 8 | V5 GPS sensor | Reads the field-perimeter strip — gives absolute (x, y, heading) |
| 20 | 2" rear tracking wheel | Measures how far we've actually rolled (without wheel slip) |
| /dev/serial1 | Jetson Nano (USB) | Sends object detections to the brain |

Wheels are **3.25" omni**, drivetrain is **6-motor blue** (450 RPM, plenty fast).

> ⚠️ **Before driving on a real robot:** measure the **distance between the left and right wheels** (in inches) and update `distance_between_wheels` in `custom/src/robot-config.cpp`. The current value (12.3") is just a placeholder.

---

## How to set up the tools

### 1. Install VS Code

Get it from https://code.visualstudio.com/. It's free.

### 2. Install the VEX Robotics Extension

In VS Code, open the **Extensions** panel (the icon that looks like four squares, or press `⇧⌘X` on Mac / `Ctrl+Shift+X` on Windows). Search for **"VEX Robotics"** and click **Install**.

This extension brings in the V5 SDK (the big bundle of headers and tools we need to build for the V5 brain).

### 3. Open this folder

In VS Code: **File → Open Folder…** → choose this folder (`vex-ai-3177b`).

### 4. Build it

Click the **VEX V5 logo** in the left sidebar, then click the **Build** button. The first build can take a minute. If it succeeds, you'll see a `build/` folder appear and a green check.

Common first-time issues:

| Problem | Fix |
|---------|-----|
| "IntelliSense can't find `vex.h`" or red squiggles everywhere | Right-click `RW-Template.v5code` → "VEX: Set as Active Project". The extension will (re)create `c_cpp_properties.json` for your computer. |
| "Cannot find arm-none-eabi-gcc" | The extension is supposed to install this. Re-install the VEX Robotics Extension from Extensions panel. |
| Build hangs / never finishes | Quit VS Code, reopen, click Build again. Sometimes the extension needs a kick. |

### 5. Upload to the brain

Plug the V5 brain into your laptop with a USB cable. Click the **Download** (or "Build & Download") button in the VEX panel. The code installs to **slot 1**.

---

## How the project is organized

```
vex-ai-3177b/
├── README.md           ← (you are here)
├── makefile            ← VEX build rules — don't edit
├── RW-Template.v5code  ← VS Code project marker — don't edit
├── vex/                ← VEX build helpers — don't edit
│
├── include/            ← RW-Template's "core" code — don't edit
│   ├── motor-control.h ← drive, turn, moveToPoint, boomerang
│   ├── pid.h           ← reusable PID controller
│   ├── utils.h         ← angle/math helpers
│   └── vex.h           ← pulls in V5 SDK headers
│
├── src/                ← RW-Template's "core" code — don't edit
│   ├── main.cpp        ← competition entry point
│   ├── motor-control.cpp
│   ├── pid.cpp
│   └── utils.cpp
│
└── custom/             ← ⭐ THIS is where we make changes ⭐
    ├── include/
    │   ├── robot-config.h   ← extern declarations of motors/sensors
    │   ├── autonomous.h     ← list of auton routines
    │   ├── user.h           ← driver/auton/pre-auton hook signatures
    │   ├── ai_jetson.h      ← VEX AI protocol (vendor — don't edit)
    │   └── ai_perception.h  ← our wrapper around the Jetson
    │
    └── src/
        ├── robot-config.cpp ← motors, sensors, ports, PID gains
        ├── autonomous.cpp   ← auton routines (drive, turn, point-to-point)
        ├── user.cpp         ← runDriver / runAutonomous / runPreAutonomous
        ├── ai_jetson.cpp    ← VEX AI protocol (vendor — don't edit)
        └── ai_perception.cpp ← our wrapper around the Jetson
```

> **Rule of thumb:** anything outside `custom/` is "the engine" — leave it alone. Anything inside `custom/` is yours to change.

---

## Doing things in the code

### Picking which auton to run

Open `custom/src/user.cpp`, find `runAutonomous()`, change `auton_selected = 1;` to whichever case you want.

```cpp
void runAutonomous() {
  int auton_selected = 1;   // ← change this number
  switch(auton_selected) {
    case 1: exampleAuton();  break;   // PID test (drives a square)
    case 2: exampleAuton2(); break;   // odometry/point-to-point test
    case 3: break;                    // (write your own!)
    ...
```

### Adding a new auton routine

In `custom/include/autonomous.h`:

```cpp
void myAwesomeAuton();
```

In `custom/src/autonomous.cpp`:

```cpp
void myAwesomeAuton() {
  driveTo(24, 2000);            // forward 24 inches, 2 sec timeout
  turnToAngle(90, 1000);        // turn right to 90°
  moveToPoint(48, 24, 1, 3000); // drive to (48, 24)
}
```

Then add it to the switch in `runAutonomous()`.

### Available motion functions (from RW-Template)

| Function | What it does |
|----------|--------------|
| `driveTo(distance, time_limit)` | Drive forward `distance` inches, give up after `time_limit` ms |
| `turnToAngle(angle, time_limit)` | Turn to face `angle` degrees |
| `moveToPoint(x, y, dir, time_limit)` | Drive to field point (x, y); `dir = 1` forward or `-1` backward |
| `boomerang(x, y, dir, angle, dlead, time_limit)` | Smooth curve to a target pose (position + heading) |
| `driveChassis(left%, right%)` | Direct tank-drive control |
| `stopChassis(brakeType)` | `coast`, `brake`, or `hold` |

### Talking to the Jetson (AI part)

Anywhere in your auton code, include the perception header and ask for what the camera sees:

```cpp
#include "../custom/include/ai_perception.h"

// Find the closest red block.
DETECTION_OBJECT block;
if (perception::findClosest(perception::Object::BlockRed, block)) {
    // mapLocation is in meters from field center — convert to inches
    double x_in = block.mapLocation.x * perception::METERS_TO_INCHES;
    double y_in = block.mapLocation.y * perception::METERS_TO_INCHES;
    moveToPoint(x_in, y_in, 1, 3000, false);
}

// Read absolute pose from the V5 GPS sensor (in inches/degrees)
auto pose = perception::gpsPose();
if (perception::gpsConnected()) {
    Brain.Screen.printAt(10, 80, "I'm at (%.1f, %.1f) heading %.1f",
                         pose.x_in, pose.y_in, pose.heading_deg);
}
```

---

## Tuning the robot

### 1. Measure the chassis (only once)

Open `custom/src/robot-config.cpp` and update:

| Variable | What to do |
|---|---|
| `distance_between_wheels` | Measure left wheel center to right wheel center, in inches |
| `vertical_tracker_dist_from_center` | Distance from robot center to the rear 2" tracking wheel (positive = behind center) |
| `vertical_tracker_diameter` | Confirm it's 2.0 if you have a 2" tracking wheel |

### 2. Tune the PID (the harder part)

Run `exampleAuton()` (auton 1). Watch how the robot drives a square. Then adjust these in `robot-config.cpp`:

```cpp
double distance_kp = 1.1, distance_ki = 0.1, distance_kd = 7;     // straight-line drive
double turn_kp = 0.3,    turn_ki = 0,   turn_kd = 2.5;           // turning in place
double heading_correction_kp = 0.6, heading_correction_ki = 0,
       heading_correction_kd = 4;                                  // staying straight while driving
```

**Tuning method (start simple):**

1. Set `ki` and `kd` to 0 first.
2. Increase `kp` until the robot just barely overshoots when turning.
3. Add `kd` slowly to dampen the overshoot.
4. Only add `ki` if the robot consistently stops short.

If you've never tuned a PID before, ask a coach, or watch:
- 1698V's video walkthrough: https://www.youtube.com/@1698V

### 3. Test the GPS sensor

The V5 GPS reads the QR-like strip on the inside of the field perimeter.

1. Place the robot on the field with a clear view of the perimeter strip.
2. Power on. After IMU + GPS calibrate, the brain screen will show:
   ```
   IMU heading: 90.0
   GPS heading: 92.3
   GPS x,y (in): 12.5, -4.2
   ```
3. **Move the robot by hand** to a known spot (e.g., the corner). The numbers should match within a few inches.

If the GPS values jump or read 0, the camera might be blocked, dirty, or aimed at the floor. Re-aim and re-test.

### 4. Test the Jetson connection

After power-on, in your auton or driver code:

```cpp
auto s = perception::stats();
Brain.Screen.printAt(10, 100, "AI: pkts=%d errs=%d %s",
                     s.packets, s.errors, s.connected ? "OK" : "NO LINK");
```

- `pkts` should be increasing (15 per second).
- `connected` should say `OK`.
- If it says `NO LINK`: the Jetson isn't sending. Check the USB cable, then on the Jetson run the VAIC_25_26 `pushback.py` script.

---

## What's next (the fun part)

Right now the robot has the foundation:

- ✅ Drives + turns + odometry
- ✅ Reads GPS for absolute position
- ✅ Listens to the Jetson for object detections
- ✅ Two test autons that prove the basics work

The next things to build:

1. **A real Push Back auton** — a state machine like:
   ```
   SEARCH    : rotate until camera sees a block
   COLLECT   : drive toward it, stop when close
   SCORE     : drive to the Long Goal, push blocks in
   RETURN    : drive back to center
   ```
   Take a look at `/Users/wzc/vex-ai-robotics/push-back-ai/include/navigation.h` for an example state machine — that was our previous project before we moved to RW-Template.

2. **Sensor fusion** — combine GPS (no drift, can glitch) with the tracking wheel (always works, drifts over time). The simple version is `fused = 0.7 * gps + 0.3 * odom`. See `reference/VAIRC_Navigation_Sensor_Guide.md` for the full story (including ROS EKF if we get that far).

3. **Two-robot coordination** — VEX AI is a 2-robot alliance. Use VEXLink (`ai_robot_link`) so the two bots can divide the field. Look at `reference/VAIC_25_26/V5Example/ai_demo/src/main.cpp` for the manager/worker pattern.

4. **Tune the Jetson model** — train YOLO26 on more Push Back images so it detects blocks reliably under gym lighting. The training scripts live in `/Users/wzc/vex-ai-robotics/vex_ai_training/`.

---

## Where to find help

| Reference (in `../reference/`) | What's there |
|---|---|
| `RW-Template/` | Pristine upstream of our base template. Diff against this folder to see what we changed. |
| `VAIC_25_26/` | Official VEX AI 2025-26 stack (Jetson Python + V5 example) |
| `lemlib/` | Reference odometry/PID/pure-pursuit code |
| `VEXAI-Exit-6A-24-25/` | Real competition team's full VEX AI codebase (closest live example) |
| `01-AI-Object-Detection-Introduction.md` | Plain-English intro to YOLO and object detection |
| `Handling Commands Documentation.md` | Walkthrough of a simpler Push Back auton (single-robot, AiVision sensor) |
| `VAIRC_Navigation_Sensor_Guide.md` | Sensor strategy guide — GPS, odometry, EKF, two-robot setup |

| Online | What's there |
|---|---|
| https://kb.vex.com/ | Official VEX knowledge base — start here for "how does this sensor work" questions |
| https://github.com/VEX-Robotics/VAIC_25_26 | Official VEX AI sample code |
| https://www.robotevents.com/VAIRC/2025-2026/QA | Official Q&A forum for VEX AI rules |

---

## A note on the existing `push-back-ai` project

There's an older version of this code at `/Users/wzc/vex-ai-robotics/push-back-ai`. It worked, but it was built directly on the VEX AI demo template instead of RW-Template, so it had less of a foundation underneath. We kept it for reference (especially the state machine and the bug-fix notes in `BUGFIXES.md`), but **`vex-ai-3177b/` is the active project** — make all new changes here.

---

## Credits

- **RW-Template** by Richard Wang (Team 1698V) — https://github.com/richardbwang/RW-Template
- **VAIC_25_26** by VEX Robotics / Innovation First — https://github.com/VEX-Robotics/VAIC_25_26
- **`ai_jetson.{h,cpp}`** by James Pearman (IFI) — MIT licensed

Have fun, and good luck this season! 🤖

— Team 3177B
