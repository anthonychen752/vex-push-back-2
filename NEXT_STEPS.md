# Next Steps — Bench Test the Robot

Before we write any more code, we need to make sure the robot **physically works** with what we have. This is a checklist you can do at the table with the robot powered on.

⏱ **Estimated time:** ~3 hours total (Steps 1–8 are ~2.5 hours; Step 9 adds another 30 min for the state-machine dry run). Do it in order — each step depends on the one before.

---

## Step 1 — Measure the chassis (10 min)

Take a tape measure to the actual robot.

| Measurement | Where to put it |
|---|---|
| Center of left wheel ↔ center of right wheel (inches) | `custom/src/robot-config.cpp` → `distance_between_wheels` |
| Robot center ↔ rear tracking wheel (inches, positive if behind center) | `custom/src/robot-config.cpp` → `vertical_tracker_dist_from_center` |
| Tracking wheel diameter (should be 2.0") | `custom/src/robot-config.cpp` → `vertical_tracker_diameter` |

> ✅ Save the file when done.

---

## Step 2 — Build the code (5 min)

1. Open `vex-ai-3177b/` in VS Code.
2. Click the **VEX V5** logo in the sidebar.
3. Click **Build**.

**Expected:** green check, no errors. If it fails, copy the first error message into chat — don't try to fix random things.

> ⚠️ **First build can take ~1 minute.** That's normal.

---

## Step 3 — Upload and verify port wiring (15 min)

1. Plug the V5 brain into the laptop with USB.
2. Click **Download** in the VS Code VEX panel.
3. On the brain, **Slot 1** should now say "vex-ai-3177b".
4. **Don't run the program yet.** First, check the wiring with the device list (Brain home screen → Devices). You should see:

| Port | Should show |
|---|---|
| 1, 2, 3 | Motor (left drive) |
| 7 | Inertial sensor |
| 8 | GPS sensor |
| 11, 12, 13 | Motor (right drive) |
| 20 | Rotation sensor (tracking wheel) |

If a port is missing or wrong, fix the wiring first.

---

## Step 4 — Driver-control smoke test (15 min)

Goal: confirm motors spin the right way.

1. **Lift the robot off the ground** (put it on a block so wheels spin free).
2. On the brain, run **Slot 1** in **Driver Control** mode.
3. Push the **left stick forward** (channel 3) — both sides of the drive should spin so the robot would move forward.
4. Push it **left** then **right** — robot should turn the way you'd expect.

**If a side spins backward:** in `custom/src/robot-config.cpp`, flip the `true`/`false` on those motor declarations:

```cpp
motor left_chassis1 = motor(PORT1, ratio6_1, true);  // ← change this bool
```

Then rebuild and retry.

---

## Step 5 — Sensor reading test (15 min)

Goal: confirm IMU, GPS, and tracking wheel give live numbers.

1. Place the robot on the field, **away from the perimeter strip blockers**.
2. Run Slot 1 in any mode. The brain screen will show the pre-auton calibration numbers:
   ```
   IMU heading: 90.0
   GPS heading: 92.3
   GPS x,y (in): 12.5, -4.2
   ```
3. **Push the robot by hand** to a known spot (e.g., the corner of the field). The GPS x,y should change to roughly match where you put it (within ±2 inches of correct).
4. **Spin the robot in place** — the IMU heading should change smoothly through 0..360.

**If GPS reads 0,0 or doesn't change:** the GPS camera is blocked, dirty, or aimed at the floor. Check the mount.

---

## Step 6 — `exampleAuton` PID test (30 min)

Goal: confirm the robot can drive a known distance and turn to known angles. **This is the most important step** — if `exampleAuton` doesn't work, no auton will.

1. **Auton 1 is already selected** in `custom/src/user.cpp` (`auton_selected = 1`).
2. Place the robot on a wide-open floor (more than 5 feet of clearance ahead).
3. Run Slot 1 in **Autonomous** mode.

**The robot should:**

- Drive forward **60 inches** (5 feet)
- Turn to **90°**, then 135°, 150°, 160°, 165°, then back to **0°**
- Drive backward **60 inches** to return roughly home

**Measure the actual distances** — does it really go 60 inches, or 50? does it really turn 90°, or 80°?

If it's off by more than ~10%, the **wheel travel constant** or **track width** is wrong:

| Symptom | Fix |
|---|---|
| Drives way too far / not far enough | `wheel_distance_in` is wrong |
| Turn is too much / too little | `distance_between_wheels` is wrong |
| Drives crooked instead of straight | Heading correction PID needs tuning |
| Overshoots and oscillates around target | Lower `distance_kp`; raise `distance_kd` |

> 🔧 Tune one variable at a time. Re-run between changes.

---

## Step 7 — Jetson + RealSense bring-up (30 min)

You already have the Jetson set up (see `vex_ai_training/VEX_AI_Orin_Nano_Setup.md` for the install steps). This section is just the **bench check** to confirm the Jetson is talking to the V5.

### 7a — Power up and confirm the AI service is running

If the Jetson was imaged from the official **VEX AI SD card image**, `pushback.py` runs automatically as a `systemd` service on boot.

1. Power up the Jetson (it has its own battery / wall power — independent of the V5).
2. SSH in (or open a terminal on the Jetson directly):
   ```bash
   sudo systemctl status vexai
   ```
   **Expected:** `active (running)`. If it says `inactive` or `failed`, jump to step 7b.
3. Tail the live log to make sure it's actually doing work:
   ```bash
   sudo journalctl -u vexai -f
   ```
   You should see lines about RealSense frames and detections at ~15 Hz. **Press `Ctrl+C` to exit the tail** (it keeps the service running).

### 7b — Manual start (if the service isn't running, or you didn't use the official image)

```bash
# Stop the auto-start service if it's there
sudo systemctl stop vexai

# Run the script by hand so you can see errors directly
cd ~/VAIC_25_26/JetsonExample      # adjust path if you cloned somewhere else
python3 pushback.py
```

**Expected output:** a continuous stream of detections. **Common errors:**

| Error | Meaning | Fix |
|---|---|---|
| `RuntimeError: No device connected` | RealSense not plugged in or kernel doesn't see it | Check USB cable; try another USB-3 port; `lsusb \| grep Intel` |
| `ImportError: pyrealsense2` | librealsense not installed | Re-run the setup steps in `VEX_AI_Orin_Nano_Setup.md` Appendix A |
| `Permission denied: /dev/ttyACM0` | User can't read the serial port | `sudo usermod -aG dialout $USER`, then log out + back in |
| `ImportError: No module named 'V5MapPosition'` | Wrong working directory | `cd` into the folder that has `pushback.py` first |

### 7c — Open the web dashboard (sanity check the model is seeing things)

The Jetson exposes a live dashboard with the camera feed + detections.

1. Find the Jetson's IP address: `hostname -I` on the Jetson.
2. From a laptop on the same network, open a browser to:
   ```
   http://<jetson-ip>:5000
   ```
3. Hold a red or blue ball in front of the RealSense. You should see a colored bounding box around it on the dashboard, and the detection count should be ≥ 1.

**If detections are low / wrong color:** the lighting in your gym differs from the training images. Use the **HSV sliders** on the dashboard to color-correct, then re-test. The values save automatically.

### 7d — Plug the Jetson into the V5 brain

This is the actual link the V5 code uses.

1. **USB cable:** Jetson's USB-A → V5 brain's **top USB-A port (the small white square one)**. **Not** the round USB-A on the side (that's for the laptop).
2. With the Jetson powered up and `pushback.py` running, run **Slot 1** on the V5 brain in **Driver Control** mode.

### 7e — Confirm V5 is receiving packets

Open `custom/src/user.cpp` and **temporarily** add this inside the `runDriver()` `while` loop, just before `wait(10, msec);`:

```cpp
auto ai = perception::stats();
Brain.Screen.clearScreen();
Brain.Screen.printAt(10, 20, "AI pkts: %d", ai.packets);
Brain.Screen.printAt(10, 40, "AI errs: %d", ai.errors);
Brain.Screen.printAt(10, 60, "AI link: %s", ai.connected ? "OK" : "DEAD");

DETECTION_OBJECT b;
if (perception::findClosest(perception::Object::BlockBlue, b)) {
  Brain.Screen.printAt(10, 80, "Blue: (%.2f, %.2f) m  conf=%.0f%%",
                       b.mapLocation.x, b.mapLocation.y, b.probability * 100);
} else {
  Brain.Screen.printAt(10, 80, "Blue: not seen");
}
```

> ⚠️ Remove this debug block once you've confirmed it works — printing every loop iteration is wasteful.

Build, upload, and run.

**Expected on the brain screen:**
- `AI pkts:` ticks up by ~15 per second.
- `AI link:` says `OK`.
- Holding a blue ball in front of the camera → "Blue: (..., ...) m" with a confidence above 50%.

### 7f — Troubleshooting `AI link: DEAD`

If `pkts` stays at 0:

| Check | What to do |
|---|---|
| Is `pushback.py` actually running? | `sudo systemctl status vexai` on the Jetson — must say `active` |
| Is the USB cable plugged into the **right** V5 port? | Top white USB-A (the "user" port), not the side USB |
| Is the cable a real data cable? | Some USB-A cables are charge-only — try a different one |
| Does the Jetson see the V5? | On Jetson: `ls /dev/ttyACM*` — should show at least `/dev/ttyACM0` |
| Is something else holding the V5's serial? | If you have VS Code's serial terminal open, close it |

If `pkts` ticks up but `errs` is also climbing fast, the serial line is noisy — try a shorter or shielded USB cable.

### 7g — GPS offset alignment (read this before driving)

> ⚠️ **CRITICAL:** the V5 GPS offset on the **Jetson** is **separate** from the offset on the **V5 brain**. Set them both, and set them the **same**.

There are two places GPS offsets live:

1. **Jetson side** — `~/.../JetsonExample/V5GPSOffset.json` (or set via the web dashboard). This affects the field-frame coordinates the Jetson reports for detected objects.
2. **V5 side** — the constructor in `custom/src/robot-config.cpp`:
   ```cpp
   gps gps_sensor = gps(PORT8, 0.0, 0.0, distanceUnits::in, 0.0);
   //                          ↑    ↑                       ↑
   //                       offset_x offset_y          heading_offset_deg
   ```

The offsets describe **where the GPS sensor is on the robot, relative to the robot's center**, in **inches** for the V5 side and **millimeters** for the Jetson side (yes, different units — that's a frequent source of bugs).

**Procedure:**
1. With the robot powered up but not driving, measure where the GPS sensor's lens is on the robot, relative to the geometric center of the robot.
2. Update the Jetson's offset (web dashboard → "GPS Offset" panel, in mm).
3. Update the V5's offset in `robot-config.cpp` (in inches), and the heading offset if the GPS isn't pointing forward.
4. **Both** must match the same physical reality. If they don't, the Jetson's reported object positions will be off relative to where the V5 thinks the robot is.

---

## Step 8 — Tying it together: drive to a detected ball (15 min)

This is the moment of truth — combine GPS, odom, and Jetson detections into one auton.

Add this routine to `custom/src/autonomous.cpp`:

```cpp
void chaseBlueBall() {
  for (int attempt = 0; attempt < 5; ++attempt) {
    DETECTION_OBJECT b;
    if (perception::findClosest(perception::Object::BlockBlue, b)) {
      double tx_in = b.mapLocation.x * perception::METERS_TO_INCHES;
      double ty_in = b.mapLocation.y * perception::METERS_TO_INCHES;
      moveToPoint(tx_in, ty_in, 1, 3000, false);
      return;
    }
    // Don't see one yet — rotate a bit and try again.
    turnToAngle(inertial_sensor.heading() + 30, 800);
  }
}
```

Declare it in `custom/include/autonomous.h`, then in `runAutonomous()` set `auton_selected = 3` (or any unused slot) and call `chaseBlueBall()`.

**Test:**
1. Place a blue ball ~1 m in front of the robot, slightly off-center.
2. Run auton.
3. Robot should rotate until it sees the ball, then drive to its field-frame coordinates.

**Expected first run:** it'll probably overshoot or undershoot. That tells us either the GPS offsets aren't aligned (step 7g), the wheel/track constants are off (step 6), or the Jetson's coordinates have an offset bug. Fix one variable at a time.

---

## Step 9 — Push Back state machine dry run (30 min)

Once `chaseBlueBall` works, the full state machine (`pushBackAutonRed` / `pushBackAutonBlue` in `autonomous.cpp`) becomes the next test. Read [`PUSH_BACK_AUTON.md`](./PUSH_BACK_AUTON.md) first if you haven't — it explains the states.

### 9a — Set placeholder coordinates to real ones

Open `custom/src/autonomous.cpp`. The Red and Blue routines have placeholder goal and return coordinates:

```cpp
cfg.goal_x_in    =  0.0;
cfg.goal_y_in    = -54.0;     // ← placeholder
cfg.return_x_in  =  0.0;
cfg.return_y_in  =  0.0;
```

Replace these with the real goal coordinates **for your alliance** from the Push Back game manual. Field origin is the center; +X right, +Y forward when standing at the **red driver station**.

### 9b — Pick the right slot

In `custom/src/user.cpp`:

```cpp
int auton_selected = 3;  // 3 = pushBackAutonRed, 4 = pushBackAutonBlue
```

Build and download.

### 9c — Run with the **intake & scorer disconnected**

The state machine has placeholder no-op stubs for the intake and scorer (see `intakeIn` / `scorerFire` in `push_back_auton.cpp`). On this first run, that's fine — we are testing **navigation and state transitions**, not pickup or scoring.

1. Place one ball of your alliance color about 24 inches in front of the robot, slightly to one side.
2. Place a second ball ~6 feet away.
3. Run autonomous.

**The brain screen** shows the current state (`SEARCH`, `APPROACH`, `COLLECT`, `SCORE`, `RETURN`, `DONE`) on the second line. **Watch for these transitions:**

| What you should see | What it means |
|---|---|
| Spins, stops, drives toward ball | `SEARCH` → `APPROACH` works |
| Slows / stops near the ball | `APPROACH` → `COLLECT` works (close enough) |
| Drives away toward goal | `COLLECT` → `SCORE` works (vision confirmed pickup or timeout fired) |
| Returns toward field center | `SCORE` → `RETURN` works |
| Stops cleanly when time runs out | `match_total_ms` guard works |

### 9d — Common issues at this stage

| Symptom | Likely cause | Fix |
|---|---|---|
| Stays in `SEARCH` forever | Camera doesn't see the ball | Check Jetson link (Step 7e); confirm ball color matches `cfg.alliance` |
| Bounces between `APPROACH` and `SEARCH` | Detection flickers / `detection_confirm_frames` too high | Lower `detection_confirm_frames` to 2; or move ball into clearer view |
| Drives past the ball during `APPROACH` | `approach_stop_distance_in` too small | Increase from 6.0 to 8.0 or 10.0 |
| Goes to `SCORE` immediately on entering `COLLECT` | Vision-only confirmation triggered because ball briefly left frame | Wire up real intake confirmation, or raise `detection_confirm_frames` |
| `SCORE` drives the wrong direction | `goal_x_in` / `goal_y_in` are mirrored or wrong | Re-check signs against the game manual |
| `ABORT` on first run | `score_timeout_ms` too short to cover the drive | Lengthen from 5000 to 7000 |

### 9e — When intake & scorer are wired up

Once the team adds an `intake_motor` (and a scorer mechanism) to `robot-config.{h,cpp}`:

1. Edit the placeholder bodies in `custom/src/push_back_auton.cpp`:
   ```cpp
   inline void intakeIn()   { intake_motor.spin(forward, 100, percent); }
   inline void intakeOut()  { intake_motor.spin(reverse, 100, percent); }
   inline void intakeStop() { intake_motor.stop(coast); }
   // and the scorerArm/Fire/Stop equivalents
   ```
2. Re-run Step 9c. Now `COLLECT` actually picks up balls and `SCORE` actually shoots.

> 💡 **Future improvement:** add a limit switch or a motor-current check inside `doCollect` so we confirm the ball is physically in the intake, not just that it disappeared from camera view.

---

## When you're done

Tell me what worked and what didn't. **Be specific** — e.g.:

> ✅ Drive works, IMU works, GPS reads x,y near corner
> ✅ AI link OK, packets at 15 Hz
> ❌ exampleAuton turns 95° instead of 90°
> ❌ exampleAuton drives 55" instead of 60"
> ❌ chaseBlueBall stops 8" short of the ball
> ❓ Web dashboard not loading — port 5000 unreachable

Based on what you find, the next coding session is one of:

| If most things work | Wire the intake / scorer motors and re-run Step 9 with real mechanism actions |
| If basic motion is off | Tune PID gains and chassis constants |
| If GPS is unreliable | Add sensor fusion (GPS + tracking wheel) |
| If `chaseBlueBall` undershoots/overshoots consistently | Re-align GPS offsets between Jetson and V5 (Step 7g) |
| If state machine bounces between states | Tune `detection_confirm_frames` and `approach_stop_distance_in` in `PBConfig` |
| If detections are wrong color | Tune Jetson HSV sliders for your gym lighting |
| If wiring is wrong | Update `robot-config.cpp` to match actual wiring |

Don't write more code until the bench test passes.

---

## Things to bring to the bench test

- [ ] V5 brain + battery (charged)
- [ ] **USB-A to USB-A** cable (the V5 brain has the small white USB-A on top — that's where the Jetson goes)
- [ ] **Charged Jetson + RealSense + mount** (already assembled)
- [ ] Wi-Fi for the Jetson (or Ethernet) so you can hit the web dashboard
- [ ] Tape measure
- [ ] Laptop with VS Code + VEX Extension installed
- [ ] Field tile (or at least a clear floor) for the auton test
- [ ] **A red ball and a blue ball** for the Jetson detection test
- [ ] (Optional) the field perimeter strip if you want to test GPS at known field positions

Good luck! 🤖
