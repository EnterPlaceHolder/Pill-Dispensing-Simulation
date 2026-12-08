# Testing and Debugging — Aaryan Jain (501375705)

## 1. Testing Records

After building the 2-capsule Pill Sorting Dispenser circuit and code in Wokwi (`https://wokwi.com/projects/481970440293954561`), we tested every menu option, button, motor action, and sensor case to make sure the system worked properly without crashing or restarting.

| Test # | Feature Tested | What We Did | Expected Result | Actual Result | Pass/Fail |
|---|---|---|---|---|---|
| 1 | **Main Menu & Buttons** | Used `UP`, `DOWN`, `OK`, `BACK`, and `MANUAL` buttons (and keyboard shortcuts) to scroll through all 6 menus. | Menu scrolls smoothly and opens/exits each screen cleanly. | All buttons responded accurately with no double-clicks. | Pass |
| 2 | **Manual Dispense (1 Pill)** | Pressed `MANUAL`, selected `Capsule 1`, quantity `1`, confirmed with `OK`, and pressed `IR PILL` (`P`) while the motor spun. | Stepper 1 spins one full rotation (`360°`), LCD shows `Pill 1/1 OK!`, and Capsule 1 count goes down by 1. | Motor rotated `0° → 360°`, IR detected the pill, and count dropped from `30` to `29`. | Pass |
| 3 | **Manual Dispense (Both Capsules, Multiple Pills)** | Selected `Both (Cap 1&2)` with quantity `2` and pressed `IR PILL` for each pill. | Capsule 1 dispenses 2 pills first, then Capsule 2 dispenses 2 pills. | Both motors spun twice in order and both counts went down by 2. | Pass |
| 4 | **IR Sensor Miss & Auto-Retry** | Dispensed 1 pill and did **not** press `IR PILL` on the first spin, then pressed it on the second spin. | LCD shows `No pill! Retry..` and motor spins once more automatically; count only drops by 1. | Motor automatically did a second `360°` spin and confirmed the pill on the retry. | Pass |
| 5 | **Jam / Empty Detection** | Dispensed pills without pressing `IR PILL` on either spin. | System stops the batch, shows `ERR:Jam/Empty!` and `Try Loosen Pills`, and returns to Home without resetting. | Showed the error message, kept the pill count unchanged, and returned to Home safely. | Pass |
| 6 | **Loosen Pills (CW/CCW)** | Opened `3.Loosen Pills`, picked Capsule 1 (and tested Capsule 2 / Both). | Motor rapidly spins back and forth CW and CCW to shake loose stuck pills. | Motor visibly oscillated CW and CCW 6 times and displayed `Loosen Complete!`. | Pass |
| 7 | **Set Schedule (Daily & Weekly)** | Opened `2.Set Schedule`, enabled Schedule #1 for Capsule 1 at `08:01` (`Daily`), saved it, and sped up the clock (`60x`). | Motor 1 automatically dispenses when clock hits `08:01`, only fires once that minute, and works again the next day. | Failed on first try (see Issue #3 below). Passed after fixing the save menu and schedule check. | Pass *(after fix)* |
| 8 | **Pill Count & Low Supply Alert** | Opened `4.Pill Count` and lowered Capsule 1 to `14` pills. | Home screen shows `LOW` instead of `OK`, and dispensing shows `LOW SUPPLY`. | `LOW` warning appeared on the Home screen and after dispensing. | Pass |
| 9 | **Set Clock** | Opened `5.Set Clock` and changed Day, Hour, and Minutes, then pressed `OK`. | Day, hour, and minutes are all visible while adjusting, and the clock updates on Home. | Failed on first try because minutes were cut off (see Issue #4 below). Passed after fix. | Pass *(after fix)* |

---

## 2. Debugging — Problems Found & How We Fixed Them

### Issue 1: Wokwi Board Error (`board not found: board-arduino-uno`)
- **What went wrong:** When we first pasted `diagram.json` into Wokwi, the simulation wouldn't load and gave the error `board not found: board-arduino-uno`.
- **Cause:** Wokwi expects the Arduino Uno part name to be `wokwi-arduino-uno`, not `board-arduino-uno`.
- **Fix:** Changed `"board-arduino-uno"` to `"wokwi-arduino-uno"` in `diagram.json`. The circuit loaded right away.

### Issue 2: Switching From Physical Parts to Wokwi Simulation
- **What went wrong:** Our original code was written for L298N motor drivers (4 pins per motor), which Wokwi does not have in its parts list, and Wokwi doesn't have a physical pill drop for an IR sensor.
- **Fix:** Switched the stepper control in `sketch.ino` and `diagram.json` to Wokwi's built-in **A4988** stepper drivers (`STEP` and `DIR` pins) and added a yellow **`IR PILL`** pushbutton on pin `D2` so we could manually trigger a pill drop or skip pressing it to test retries and jams.

### Issue 3: Scheduling Menu Worked, But Motors Didn't Spin
- **What went wrong:** We could edit a schedule on the LCD, but nothing actually happened on the stepper motors afterward.
- **Causes:**
  1. Pressing `OK` on `Days: Daily` forced you into a 7-step `Custom Days` screen (`SUN` to `SAT`) before reaching `>> SAVE SCHED <<`. Pressing `BACK` threw away the changes instead of saving.
  2. There was a bug in `checkSchedules()` where the minute check didn't properly reset after the minute passed, which could stop daily schedules from triggering again the next day.
  3. On the A4988 drivers in `diagram.json`, `GND.2`, `VMOT`, and `ENABLE` weren't wired yet, and the motor spin was fast enough without an angle display that a full `360°` spin looked like it barely moved.
  4. Since the clock ran in real time (`1x`), waiting several real minutes for a scheduled time made it seem like nothing was happening.
- **Fix:**
  - Updated `Days` so picking `Daily`, `Mon-Fri`, or `Sat-Sun` goes straight to `>> SAVE SCHED <<` (and only opens the 7-day picker if you choose `Custom..`), then shows `Sched #X Saved!` and goes back to the Home screen.
  - Fixed the `else` reset in `checkSchedules()`.
  - Connected `GND.2`, `VMOT`, and `ENABLE` on both A4988 drivers, slowed the dispense spin to ~1.6 seconds per revolution, and turned on the angle readout (`"display": "angle"`) on both motors.
  - Added a **`6.Sim Speed`** menu (`1x`, `10x`, `60x`) so we can speed up the clock and watch scheduled dispenses happen in seconds.

### Issue 4: Minutes Not Showing When Setting the Clock
- **What went wrong:** In `5.Set Clock`, pressing `UP`/`DOWN` changed the minutes and saved the right time when confirmed, but you couldn't see the minutes on the screen while adjusting them.
- **Cause:** `"Set Clock MON 08:00"` was 19 characters long, so the `:00` got cut off past the 16-character width of the 16×2 LCD. A few other menus (`Home`, `Qty: 10`, and `Pills: 200`) were also slightly over 16 characters.
- **Fix:** Shortened the clock line to `"Clock: MON 08:00"` (exactly 16 characters) and trimmed the other screens so every line fits cleanly inside 16 characters.

---

## 3. Design Iterations

1. **4 Capsules → 2 Capsules:** Our initial proposal had 4 medication slots in one shared rotating shell. We simplified the prototype to **2 independent capsules** (each with its own stepper motor feeding one shared chute and one IR sensor), which is easier to control and fits comfortably on a single Arduino Uno R3.
2. **L298N → A4988 Drivers:** Moving from 4-wire L298N drivers to A4988 `STEP/DIR` drivers cut our motor pins in half (from 8 pins down to 4 pins), leaving plenty of pins for the LCD, IR sensor, and 5 navigation buttons.
3. **Easier Menus & Demo Controls:** Added a dedicated `MANUAL` dispense button, simplified the schedule-saving steps, added `Sim Speed` (`1x / 10x / 60x`), and added Serial Monitor commands (`DISP`, `LOOSEN`, `TIME`, `SPEED`, `STATUS`) to make testing and demos much faster.

---

## 4. Software Optimizations & MTE301 C++ Structure

- **Object-Oriented Design (OOP):** Encapsulated the stepper motors (`TStepperDriver`) and debounced buttons (`TButton`) into clean C++ classes with private member fields, constructor initializer lists, and scoped `enum class` states (`EScreen`, `EButton`) matching MTE301 C++ conventions.
- **Saving Arduino Uno RAM:** The Arduino Uno only has 2 KB of RAM, so we wrapped LCD and Serial text in `F("...")` to store strings in Flash memory instead of RAM, and used `const` variables (`kNumCapsules`, `kStepsPerDispense`, etc.) instead of `#define` macros.
- **Compact Weekly Schedules:** Stored all 7 days of the week in a single `unsigned char` bitmask (`fDayMask`, 1 bit per day) using bitwise operators (`<<`, `&`, `^=`) instead of 7 separate variables per schedule.
- **Interrupt-Based IR Sensor:** Put the IR sensor on hardware interrupt pin `D2` (`INT0`) with `volatile` shared flags and a `40 ms` debounce so a falling pill isn't missed while the stepper motor is spinning, and only armed the sensor during dispensing so random noise doesn't cause false counts.
- **Cleaner LCD & EEPROM Usage:** Added a `gScreenDirty` flag so the LCD only redraws when something changes (preventing screen flicker), and used `EEPROM.put()` with a simple XOR checksum so schedules and pill counts are only written when changed and stay saved across power-offs.
