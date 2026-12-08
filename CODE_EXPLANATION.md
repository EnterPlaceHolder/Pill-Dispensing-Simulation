# How `sketch.ino` Works — Plain-English Code Guide

This guide explains every part of [sketch.ino](./sketch.ino) in plain English: what all the weird prefixes (`g`, `k`, `f`, `T`, `E`) and keywords (`F(...)`, `volatile`, `enum class`, bitmasks, interrupts) mean, and how the whole program works step by step.

---

## 1. Quick Cheat Sheet: What All the Weird Letters & Keywords Mean

Most of the single-letter prefixes come directly from the **MTE301 C++ naming convention** (Lecture 3, Slide 8):

| Symbol / Prefix | Stands For | Example in Code | Plain-English Meaning |
|---|---|---|---|
| **`k`** | **k**onstant | `kNumCapsules`, `kM1StepPin` | A fixed setting or pin number that never changes while the program runs (`const int`). |
| **`g`** | **g**lobal | `gLcd`, `gMotors`, `gClock`, `gStore` | A variable created outside all functions so **every** function (`setup`, `loop`, `HandleButton`, etc.) can share it. |
| **`f`** | **f**ield | `fStepPin`, `fHour`, `fDayMask` | A variable that belongs *inside* a `class` or `struct` (e.g., `gClock.fHour`). |
| **`T`** | **T**ype | `TStepperDriver`, `TButton`, `TSchedule` | A custom `class` or `struct` type we defined ourselves. |
| **`E`** | **E**num | `EButton`, `EScreen` | A fixed list of named choices (`enum class`). |
| **`F("...")`** | **F**lash memory | `Serial.println(F("Hello"))` | **Arduino trick (not MTE301):** Keeps text in the Arduino's big **32 KB Flash** instead of copying it into the tiny **2 KB RAM** so the Uno doesn't run out of memory and crash. |
| **`volatile`** | Can change anytime | `volatile bool gIrPillDetected` | Tells the compiler: *"An interrupt can change this variable behind your back — always check its real value in memory."* (MTE301 Lecture 5) |
| **`nullptr`** | Null pointer | `ShowStatusMessage("Clock Updated!", nullptr, 700)` | Modern C++ way of saying "nothing / blank" when there is no second line of text to show. |
| **`const T &`** | Read-only reference | `const TSchedule & sc` | Lets us read a schedule directly without wasting RAM making a copy of it. |
| **`static_cast<...>(...)`** | Safe type cast | `static_cast<unsigned char>(1 << d)` | Converts one number type into another safely in C++. |
| **`1000UL`** | **U**nsigned **L**ong | `1000UL` | Forces a number to be a large positive 32-bit integer (regular `int` on Arduino Uno maxes out at `32,767`, which overflows easily with milliseconds). |
| **`++i`** | Increment by 1 | `for (int i = 0; i < 5; ++i)` | Same idea as `i++` (adds 1 to `i`), matching MTE301 C++ style. |

---

## 2. The Big Picture: How Arduino Runs This Code

Every Arduino program has two main functions at the bottom of the file:

1. **`setup()`** — Runs **once** when the Arduino powers on:
   - Starts Serial Monitor (`115200` baud) so you can see logs and type test commands.
   - Initializes the 2 stepper motors (`gMotors[0].Begin()`, `gMotors[1].Begin()`).
   - Connects the IR sensor pin (`D2`) to a hardware interrupt (`attachInterrupt`).
   - Initializes the 5 navigation buttons (`gButtons[0..4].Begin()`).
   - Turns on the I2C LCD screen and shows `"Pill Dispenser / 2-Cap Wokwi Sim"`.
   - Loads saved pill counts and schedules from **EEPROM** (`LoadSettings()`).

2. **`loop()`** — Repeats **forever** (hundreds of times per second):
   1. **`UpdateSoftClock()`** — Checks `millis()` and ticks the clock forward (`second → minute → hour → day`).
   2. **`PollSerial()`** — Checks if you typed a command like `DISP 1 2` in the Serial Monitor.
   3. **`ReadButtonPress()` → `HandleButton(btn)`** — Checks if any button was pressed and updates the menu or triggers an action.
   4. **`CheckSchedules()`** — Checks if the current day & time match any enabled schedule; if so, dispenses automatically.
   5. **`RenderHomeScreen()` / `RenderScreen()`** — Updates the LCD screen (only redrawing when needed so it doesn't flicker).

---

## 3. Section-by-Section Walkthrough of `sketch.ino`

### A. Libraries (`#include`)
- `<Wire.h>` — Built-in library for **I2C** communication (uses pins `A4` SDA and `A5` SCL).
- `<EEPROM.h>` — Built-in library to save data inside the Arduino's permanent memory (survives power-off).
- `<LiquidCrystal_I2C.h>` — External library that lets us write text to the 16×2 I2C LCD with `gLcd.print(...)`.

### B. Constants & Pin Assignments
All hardware pins and tuning values are declared as `const` variables at the top so they are easy to find and edit:
- **Motors:** Motor 1 uses `D4` (`STEP`) and `D5` (`DIR`); Motor 2 uses `D6` (`STEP`) and `D7` (`DIR`).
- **Motion tuning:** `kStepsPerDispense = 200` means one full `360°` turn (each step on a NEMA 17 is `1.8°`, and `200 × 1.8° = 360°`). `kDispenseStepUs = 8000` means each step takes `8 ms`, so one full turn takes `200 × 8 ms = 1.6 seconds` (easy to see in Wokwi).
- **Buttons:** Wired to `A0`, `A1`, `A2`, `A3`, and `D3`.
- **IR Sensor:** Wired to `D2` (one of the two hardware interrupt pins on an Arduino Uno).

### C. Enumerations (`EButton` and `EScreen`)
Instead of using confusing magic numbers like `if (screen == 4)`, we give every button and every menu page a readable name:
- `EButton`: `kNone`, `kUp`, `kDown`, `kSelect`, `kBack`, `kManual`
- `EScreen`: `kHome`, `kMainMenu`, `kManualCap`, `kManualQty`, `kManualConfirm`, `kSchedList`, `kSchedEditField`, `kSchedEditCustomDays`, `kLoosenSelect`, `kInvSelect`, `kInvEdit`, `kClockEdit`, `kSimSpeed`

### D. Class 1: `TStepperDriver` (Controlling the A4988 Stepper Drivers)
This class hides the low-level pin toggling behind clean methods:
- **`Begin()`**: Sets the `STEP` and `DIR` pins as `OUTPUT`.
- **`StepOne(dir, stepDelayUs)`**:
  - Sets `DIR` to `HIGH` (clockwise) or `LOW` (counter-clockwise).
  - Pulses `STEP` `HIGH` for half the delay, then `LOW` for half the delay. Every `LOW → HIGH` pulse makes the A4988 move the motor by **1 step (`1.8°`)**.
- **`MoveSteps(steps, stepDelayUs)`**: Loops `abs(steps)` times to spin CW (positive) or CCW (negative).
- **`LoosenPills(...)`** (the aggressive pill-loosening mode):
  - Loops `kLoosenCycles` (6) times.
  - Alternates shorter (`45` steps) and wider (`67` steps) sharp bursts clockwise, pauses `40 ms`, jerks counter-clockwise (`+8` extra steps), pauses `40 ms`, then snaps `+8` steps back.
  - Because `currentSweep - (currentSweep + 8) + 8 = 0`, the motor shakes aggressively to break up jammed pills while ending back at its starting angle!

### E. Class 2: `TButton` (Reading Pushbuttons Cleanly)
Two important Arduino concepts happen here:
1. **`INPUT_PULLUP` (Active-LOW logic):**
   - Each button is wired between an Arduino pin and `GND`.
   - Turning on Arduino's built-in pull-up resistor holds the pin `HIGH` (`5V`) when untouched.
   - Pressing the button connects it to `GND`, pulling the pin **`LOW` (`0V`)**. So `LOW == pressed`!
2. **Debouncing (`WasPressed(nowMs)`):**
   - Mechanical buttons physically bounce/chatter for a few milliseconds when clicked, which could look like 5 clicks instead of 1.
   - `TButton` waits until the pin stays steady for `kBtnDebounceMs` (`40 ms`), and only returns `true` **once** when it transitions from `HIGH` to `LOW`.

### F. Structs & How Weekly Day Bitmasks Work (`TSchedule`, `TSavedData`, `TSoftClock`)
- **`TSchedule`** holds one schedule's settings: enabled (`true/false`), capsule (`0` or `1`), hour (`0–23`), minute (`0–59`), quantity (`1–10`), and **`fDayMask`**.
- **How `fDayMask` stores all 7 days in 1 byte (8 bits):**

  | Bit | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 | Bit 0 |
  |---|---|---|---|---|---|---|---|
  | **Day** | Sat | Fri | Thu | Wed | Tue | Mon | Sun |
  | **Daily (`0x7F`)** | `1` | `1` | `1` | `1` | `1` | `1` | `1` |
  | **Mon–Fri (`0x3E`)** | `0` | `1` | `1` | `1` | `1` | `1` | `0` |
  | **Sat–Sun (`0x41`)** | `1` | `0` | `0` | `0` | `0` | `0` | `1` |
  | **Mon only (`1 << 1`)** | `0` | `0` | `0` | `0` | `0` | `1` | `0` |

  - **Check if today is enabled:** `(sc.fDayMask & (1 << gClock.fDayOfWeek)) != 0`
  - **Toggle a single day ON/OFF (Custom Days menu):** `gEditSched.fDayMask ^= (1 << gCustomDayCursor)` (XOR flips just that 1 bit!).

### G. IR Sensor & Hardware Interrupt (`OnIrSensorInterrupt`)
**Why use an interrupt instead of just checking `digitalRead` in `loop()`?**
While the motor is spinning 200 steps inside a `for` loop (`~1.6 seconds`), `loop()` is busy stepping the motor. If a pill drops through the IR beam halfway through the spin, normal code could miss it.

By attaching pin `D2` to **`OnIrSensorInterrupt()`**:
1. Right before spinning, `ArmIrSensor()` resets `gIrPillDetected = false` and sets `gIrArmed = true`.
2. The instant the IR sensor pulls `D2` `LOW` (`FALLING` edge), the Arduino CPU automatically pauses for a few microseconds, runs `OnIrSensorInterrupt()`, verifies it isn't noise (`40 ms` debounce), and sets `gIrPillDetected = true`.
3. Right after the spin + drop wait finishes, `DisarmIrSensor()` sets `gIrArmed = false` so dust or accidental bumps while idle never cause false triggers.
4. `noInterrupts()` / `interrupts()` temporarily pause interrupts for a tiny moment when reading or resetting those shared `volatile` flags so they never get corrupted mid-read.

### H. Dispensing & Automatic Retry (`SpinOnceAndCheckIr`, `DispenseSinglePill`, `DispensePills`)
Here is the exact flow when dispensing `qty` pills from a capsule:
1. **`SpinOnceAndCheckIr(capsuleIdx)`**:
   - Arms IR sensor.
   - Spins the chosen stepper `200` steps (`360°`).
   - Waits up to `1800 ms` (`kPillDropWaitMs`) for the pill to tumble past the IR sensor (breaks out early the instant a pill is detected!).
   - Disarms IR sensor and returns `true` (pill detected) or `false` (no pill detected).
2. **`DispenseSinglePill(capsuleIdx)`**:
   - Calls `SpinOnceAndCheckIr()` for Attempt 1.
   - If `true` → done!
   - If `false` → prints `"No pill! Retry.."` on the LCD and calls `SpinOnceAndCheckIr()` **one more time** (`kMaxRetrySpins = 1`).
   - If still `false` → returns `false` (jammed or empty).
3. **`DispensePills(capsuleIdx, qty, reason)`**:
   - Loops `1` to `qty`, calling `DispenseSinglePill()` for each pill.
   - On success: increments `confirmed`, subtracts `1` from `gStore.fInventory[capsuleIdx]`, and shows `Pill 1/2 OK!`.
   - On failure: shows `ERR:Jam/Empty!`, stops the rest of the batch (so it doesn't keep spinning an empty/jammed hopper), and suggests `Try Loosen Pills` — without crashing or resetting.
   - Saves updated counts to EEPROM and shows the summary (`Done`, remaining pills, or `LOW SUPPLY` if `<= 14`).

### I. Built-In Software Clock & `Sim Speed` (`UpdateSoftClock`)
Because there is no external RTC chip, the Arduino tracks time using **`millis()`** (a built-in stopwatch that counts milliseconds since power-up):
- At **`1x` speed**: `msPerSimSec = 1000 / 1 = 1000 ms` (1 simulated second per 1 real second).
- At **`10x` speed**: `msPerSimSec = 1000 / 10 = 100 ms` (1 simulated minute every 6 seconds).
- At **`60x` speed**: `msPerSimSec = 1000 / 60 = 16 ms` (1 simulated minute every ~1 second — great for testing schedules fast!).
- Every time `now - gClock.fLastTickMs >= msPerSimSec`, it adds 1 second and rolls over `60s → 1m`, `60m → 1h`, `24h → next day`.
- It breaks out of the `while` loop right when a new minute starts so `CheckSchedules()` is guaranteed to run at `:00` and never skip over a scheduled minute at `60x` speed!

### J. Weekly & Daily Scheduler (`CheckSchedules`)
Runs every `loop()` cycle and checks all 4 schedules (`i = 0..3`):
1. Skip if `!sc.fEnabled` (OFF).
2. Skip if today's bit is `0` in `sc.fDayMask`.
3. If `sc.fHour == gClock.fHour && sc.fMinute == gClock.fMinute`:
   - Check `gLastTriggeredMin[i] != currentDayMinute` so it fires **only once** during that minute (otherwise it would keep dispensing over and over during `08:01`!).
   - Record `gLastTriggeredMin[i] = currentDayMinute` and call `DispensePills(..., "AUTO")`.
4. Once the clock moves to a different minute (`else`), reset `gLastTriggeredMin[i] = -1` so the schedule is ready to fire again tomorrow.

### K. Saving Data Across Power-Off (`EEPROM` & `ComputeChecksum`)
- `EEPROM.put(0, gStore)` writes the entire `gStore` struct (inventory + all 4 schedules) into permanent memory (and only writes bytes that actually changed).
- On boot, `LoadSettings()` reads EEPROM back. How does it know if the Arduino is brand-new (full of random `0xFF` bytes) vs. containing real saved settings?
  - **`fMagic` (`0x5046`)**: A signature stamp confirming our program wrote this data.
  - **`fChecksum`**: Combines every field using XOR (`^`). If even one byte is corrupted or blank, the checksum won't match, so `InitDefaultSettings()` loads clean defaults (`30` pills each, Schedule #1 ON at `08:01`).

### L. Menu State Machine (`RenderScreen` + `HandleButton`)
Think of the LCD interface as a map of screens stored in `gCurrentScreen`:
- **`RenderScreen()`** uses a `switch (gCurrentScreen)` to draw whatever screen you are currently on.
  - It checks **`gScreenDirty`** first: if nothing changed since the last loop, it immediately returns! That stops the LCD from clearing and flickering 500 times a second.
  - Every string is kept `<= 16` characters so nothing gets cut off on the 16×2 display.
- **`HandleButton(btn)`** uses the same `switch (gCurrentScreen)` to decide what `UP`, `DOWN`, `OK`, `BACK`, and `MANUAL` do on that screen (for example, `UP` scrolls the menu on `kMainMenu`, increases quantity on `kManualQty`, or increments the hour/minute on `kClockEdit`).

### M. Serial Monitor Commands (`PollSerial` & `NextIntToken`)
Lets you control or test the dispenser by typing commands at `115200` baud:
- Reads one line up to `\n` into a `String`, trims spaces, and checks what command it starts with (`DISP`, `LOOSEN`, `TIME`, `SPEED`, `INV`, `STATUS`, `HELP`, or single letters `u/d/s/b/m`).
- **`NextIntToken(line, pos, outValue)`** skips spaces, grabs the next chunk of digits, and converts it to an `int` using `.toInt()` — e.g., `"DISP 1 2"` extracts `cap = 1` and `qty = 2`.

---

## 4. Common Questions a Professor / TA Might Ask (Quick Answers)

- **"Why did you use an interrupt on pin D2 for the IR sensor?"**
  > Because the stepper motor runs in a blocking step loop (`~1.6 s`). Using hardware interrupt `INT0` on `D2` guarantees a fast-falling pill is caught even mid-spin, and disarming the interrupt when idle prevents dust/vibration misfires.
- **"Why did you put `F(...)` around strings?"**
  > The Arduino Uno only has `2 KB` of SRAM. `F("...")` keeps constant text in the `32 KB` Flash memory so the Uno doesn't run out of RAM.
- **"How does weekly scheduling work without using a huge array?"**
  > Each schedule uses a 1-byte bitmask (`fDayMask`) where bits 0–6 represent Sunday through Saturday. Checking today's day is a single bitwise AND (`fDayMask & (1 << dayOfWeek)`).
- **"How do you prevent a schedule from dispensing multiple times during the same minute?"**
  > `gLastTriggeredMin[i]` stores the minute (`hour * 60 + minute`) when schedule `i` fired. It won't fire again while the clock is still on that minute, and resets to `-1` once the minute changes so it triggers again the next day.
- **"How does the loosen function avoid throwing off the disc position?"**
  > Each cycle rotates CW by `currentSweep`, reverses CCW by `currentSweep + 8`, and snaps CW by `8`, so the net displacement per cycle is `0` steps.
