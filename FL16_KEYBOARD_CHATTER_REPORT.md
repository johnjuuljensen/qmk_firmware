# Framework Laptop 16 keyboard: double and triple keypresses on M , . -

Investigation of 20 December 2026. One Framework Laptop 16 (AMD Ryzen 7040), Danish ISO keyboard module, BIOS 04.05, Windows 11, keyboard and numpad firmware 0.3.1.

## Summary

- Lowercase `m` and `,` (and less often `.` and `-`) sometimes come out doubled or tripled. Left Ctrl is also unreliable, for example Left Ctrl + C or V not registering. Capitals never double. It started after the BIOS, keyboard firmware and Windows Secure Boot updates. How often it happens varies a lot from day to day.
- All of these keys are on the same sense line of the keyboard matrix, KSI0. Left Ctrl is on KSI1.
- The firmware reads KSI0 straight after switching to a new column, with no settle time. The line has not settled yet, so:
  1. pressed keys on KSI0 read about 0.7 V, against about 0.3 V on KSI2-KSI7.
  2. a key moving through its travel leaves a phantom reading on the next column of KSI0 (1.7-2.9 V, even on positions where there is no key).
- The phantom is below the 2.9 V "something is pressed" level, so the firmware counts a second pressed key on that line and raises the line's threshold from 1.0 V to 2.0 V. A key that is half way down (1.0-2.0 V) then counts as pressed while the phantom is there and as released when it is not. That gives double, triple and quadruple presses from a single keystroke.
- Capitals are typed with Right Shift, which is also on KSI0. While it is held, the threshold is at least 2.0 V anyway, so the phantom does not change anything. That is why capitals never double.
- Fix: wait 20 µs after switching column, before the first reading. With that, KSI0 reads about 0.43 V and the phantom almost disappears (93 of 100 logged scans before, 3 after).
- The charger and the keyboard backlight make no measurable difference.
- Not explained: why it started after the updates. The scan and threshold code has not changed since firmware 0.2.4 (November 2023), and the keyboard most likely shipped with 0.2.9.

## Background: how the keyboard reads keys

The keyboard module has its own RP2040 chip running Framework's QMK firmware (`keyboards/framework/matrix.c`). The keys form a matrix of 16 columns (KSO0-15) and 8 sense lines (KSI0-7). For every column the firmware drives the column low, then reads the 8 sense lines one after the other through an analog multiplexer and the ADC. A pressed key pulls its sense line down. Unpressed is about 3.3 V.

Which keys share a sense line has nothing to do with where they sit on the keyboard.

Bottom two rows of the ISO keyboard:

| Key | Sense line | Column |
|---|---|---|
| Left Shift | KSI1 | 9 |
| `<` | KSI5 | 11 |
| Z | KSI1 | 5 |
| X, C, V | **KSI0** | 5, 0, 6 |
| B, N | KSI1 | 6, 7 |
| M | **KSI0** | 7 |
| `,` | **KSI0** | 10 |
| `.` | **KSI0** | 8 |
| `-` | **KSI0** | 13 |
| Right Shift | **KSI0** | 9 |
| Left Ctrl | KSI1 | 12 |
| Fn | KSI2 | 2 |
| Win | KSI3 | 1 |
| Alt | KSI1 | 3 |
| Space | KSI1 | 4 |
| AltGr | **KSI0** | 3 |
| Right Ctrl | **KSI0** | 12 |
| Arrows | KSI1 (up, down), KSI2 (right), KSI6 (left) | |

KSI0 also has Delete, Q and Ø, plus three positions with no key (columns 4, 11, 15). This comes from `keyboards/framework/iso/iso.h` and the default keymap.

Whether a key counts as pressed depends on how many readings on its sense line are below 2.9 V. This is the "dynamic threshold" from commit 771d183c1a, firmware 0.2.4:

| Readings below 2.9 V on the line | Key counts as pressed below |
|---|---|
| 0 or 1 | 1.0 V |
| 2 | 2.0 V |
| 3 | 2.5 V |
| 4 or more | 2.9 V |

Debounce is QMK's `sym_defer_g` at 5 ms. It has been the same in every release since 0.2.0.

## What was measured

### Tools

All of these are in the investigation repo, https://github.com/johnjuuljensen/fw16-keyboard-chatter:

- **KeyChatterTest**: a Windows app that records every key three ways:
  - **Raw**: Windows Raw Input, what the keyboard sent.
  - **Typed**: the key messages applications receive.
  - **Voltage**: the firmware's own debug console (QMK console, HID usage page 0xFF31). The stock firmware prints the ADC voltage of every key it counts as pressed, on every scan.

  It flags a **double** when the same key is pressed again less than 40 ms after it was released. No one can do that on purpose. It also records Ctrl combinations, Windows auto-repeat, whether the laptop is plugged in, and the backlight setting.
- **tools/analyze_voltages.py**: summarises voltages per key from a console log.
- **tools/build_fw.sh**: builds the firmware in Docker (`qmkfm/qmk_cli`, with Python 3.12 for the 2023 QMK tooling).
- **KbFlash**: flashes a `.uf2` the way Framework's updater does. It sends raw HID command `0x0B 0xFE`, waits for the `RPI-RP2` drive, copies the file, and waits for the keyboard to come back.
- **keytest-results/**: every saved run (summary, all key events, all voltage samples, raw console output, and a list of doubles with what other keys were doing around them).

### 1. Voltage per sense line (stock 0.3.1)

Typical reading of a pressed key, recorded while typing and holding keys:

| Sense line | Keys (examples) | Typical pressed reading |
|---|---|---|
| KSI0 | M 0.73, `,` 0.69, `.` 0.71, `-` 0.73, C 0.56, Right Shift 0.77 | **0.56-0.77 V** |
| KSI1 | Left Ctrl 0.53, Space 0.44, Z B N 0.43-0.44 | 0.43-0.53 V |
| KSI2-KSI7 | all other letters, digits, Win, Backspace | 0.28-0.32 V |

Most keys are alone on their line when pressed, so their limit is 1.0 V. Keys on KSI0 had about 0.3 V of margin, the others about 0.7 V.

When two keys on KSI0 are held together (Right Ctrl + C), both read 1.76-1.88 V against a 2.0 V limit.

### 2. Charger and backlight

The same short test (hold M , . - J, Left Ctrl, Left Ctrl + C/V, Right Ctrl + C for 3 s each, then tap M, `,`, Left Ctrl + C and J 20 times each) in four runs:

| Run | Power | Backlight | Doubles |
|---|---|---|---|
| 1 | battery | on | 1 (M) |
| 2 | battery | off | 1 (`,`) |
| 3 | charger | off | 0 |
| 4 | charger | on | 0 |

The typical voltages were identical in all four runs, to the millivolt (M 0.729 V, `,` 0.687 V, J 0.306 V). Two doubles in about 270 taps on KSI0 keys is too few to compare conditions. There is no sign that the charger or the backlight matters.

Both doubles had the same pattern: the key is released, comes back 17-21 ms later and stays down for less than 15 ms.

### 3. Slow presses trigger it reliably (stock 0.3.1)

Pressing M , . - very slowly, so the key spends time half way down:

| Key | Presses | Doubles |
|---|---|---|
| `,` | 34 | 10 |
| `-` | 20 | 4 |
| M | 71 | 5 |
| `.` | 25 | 1 |

No other key was involved in any of the 20 doubles. In one case comma went down and up 6 times in about 200 ms from one press. While half pressed, comma was counted as pressed at 1.1-1.7 V, which is above its own 1.0 V limit. So the firmware must have believed a second key on KSI0 was pressed.

Two single-scan phantom readings also showed up in the stock debug output:
- `KSO11, KSI0` (no key at that position) at 1.92-1.99 V while comma (KSO10) was moving
- `KSO9, KSI0` (Right Shift) at 1.87 V in the scan where period (KSO8) went from 0.71 V to 1.96 V on release

In both cases the phantom is on the same sense line, one column later, which is the first reading after the column switch.

### 4. Diagnostic firmware (0.3.1 + extra printout)

The stock firmware only prints readings it counts as pressed. Branch `diag/v0.3.1-hidden-readings` also prints every reading below 2.9 V that it does *not* count as pressed, together with the limit it used and a scan counter.

With slow presses of comma:

- In **93 of 100** logged scans there was a phantom at KSI0 / KSO11 (no key there), at **1.73-2.88 V** (median 2.62 V). That is just under the 2.9 V counting level.
- With comma half pressed (1.0-2.0 V):

| Phantom present? | Limit | Comma counted as | Scans |
|---|---|---|---|
| yes | 2.0 V | pressed | 44 |
| no | 1.0 V | not pressed | 4 |

- So whether comma counts as pressed is decided by a reading from an empty position, hovering just under the 2.9 V counting level.
- 48 presses gave 5 doubles. The two Windows auto-repeats in this run came from presses held just over 0.5 s, the Windows repeat delay. They were normal.

Scan rate with this build: about 700 scans per second, about 1.4 ms per scan or about 90 µs per column. That puts about 11 µs between reading one sense line and the next. The debug printing slows the scan down, so stock is probably a bit faster.

This explains the per-line voltages in section 1:

| Sense line | Read after the column switch | Pressed key reads |
|---|---|---|
| KSI0 | immediately | 0.7 V |
| KSI1 | after about 11 µs | 0.45-0.53 V |
| KSI2-7 | after about 22 µs or more | 0.30 V |

### 5. With a 20 µs settle time

Branch `diag/settle-20us` is the diagnostic firmware plus `wait_us(20)` after each column is driven low:

| | Without settle time | With 20 µs |
|---|---|---|
| `,` typical pressed reading | 0.69 V | **0.43 V** |
| M typical pressed reading | 0.73 V | **0.45 V** |
| Phantom at KSI0 / KSO11 | 93 of 100 logged scans, 1.7-2.9 V | **3 scans**, 2.80-2.87 V |

Slow presses could still produce the occasional double:

| Key | Presses | Doubles |
|---|---|---|
| `,` | 33 | 2 |
| M | 22 | 1 |
| J | 19 | 1 |

J is on KSI7, which was never affected by the phantom. The remaining diagnostic lines show only the key itself sitting between 1.0 and 2.9 V. A key held exactly at the 1.0 V limit flickers from ordinary noise, because there is no hysteresis and the debounce is only 5 ms. That applies to any key and only when a key is held right at the edge, which is hard to do on purpose and rare in normal typing. Two of the four doubles had gaps of 37-40 ms, close to the 40 ms detection limit, so they may partly be real small re-presses. The test was stopped early, so the numbers are small.

## The fix

Fork: https://github.com/johnjuuljensen/qmk_firmware

- `fl16-settle-after-column-switch`: on top of Framework's current development branch `fl16-2026-f9`, where the open pull requests #57 and #60 are targeted. `matrix.c` is identical there and in v0.3.1.
- `fl16-v0.3.1-settle-after-column-switch`: the same change on the v0.3.1 tag, the version that was tested.

The change is in `keyboards/framework/matrix.c`:

```c
// Time for the rows to settle after driving a column low, before the first ADC read
#ifndef MATRIX_COL_SETTLE_US
#    define MATRIX_COL_SETTLE_US 20
#endif
...
        drive_col(col, false);
        wait_us(MATRIX_COL_SETTLE_US);
```

It costs 16 × 20 µs, about 0.3 ms per scan. All Framework 16 modules use this `matrix.c` (ANSI, ISO, JIS, Copilot, numpad, macropad), so it applies to all of them. It builds for ISO and ANSI. Only ISO was tested on hardware.

### How it compares with the open pull requests

- **#57** raises debounce to 20 ms for all modules (`sym_defer_g`).
- **#60** uses 20 ms per-key debounce (`sym_defer_pk`), ANSI only.
- Both wait longer before accepting a change, so a flicker has to last longer to get through. Every keypress and release gets up to 20 ms later.
- The settle time stops the KSI0 phantom from happening and adds no delay to keypresses.
- The approaches can be combined. A longer debounce would also cover the remaining "key held exactly at the limit" case.

## Not explained / not done

- **Why it started after the updates.** The scan, threshold and debounce code is the same in 0.2.9 and 0.3.1. Only suspend and lid handling changed. The keyboard was ordered in October 2024, so it most likely came with 0.2.9, but the old version could not be confirmed: Windows had no record of it. The BIOS update could have changed something electrical, but that was not tested.
- **Day-to-day variation** is not explained. Typing style and finger pressure are the obvious candidates, since half pressed keys are the trigger. Temperature and humidity are possible too.
- The locally built stock 0.3.1 (control build) was not tested on the keyboard. The local builds use GCC 15.2 and are not byte-identical to Framework's release.
- Only one keyboard was measured. No other Framework 16 was available for comparison.
- Long-term effect in normal typing over several days has not been measured yet.
- Hysteresis (release only clearly above the press limit) was considered for the "key held at the limit" case but not built, to keep the fix simple.

## Files

These paths are in https://github.com/johnjuuljensen/fw16-keyboard-chatter:

| What | Where |
|---|---|
| Built firmware | `firmware/` (`official/` = Framework's 0.3.1 ISO, checksum verified against the release notes) |
| Test runs | `keytest-results/` |
| Test app | `KeyChatterTest/` |
| Flash tool | `KbFlash/` |
| Console reader | `KbConsole/` |
| Build and analysis scripts | `tools/` |

The firmware source is the fork, https://github.com/johnjuuljensen/qmk_firmware.

The data behind section 1 is a first recording that captured everything typed on the laptop for a few minutes, so it is not included. The test runs below only record keys while the test app is in front, and the same voltages show up in them.

Findings were posted on issue #56: https://github.com/FrameworkComputer/qmk_firmware/issues/56#issuecomment-7888888497

### Test runs

All runs are stock 0.3.1 unless noted, ISO module, 20 Dec 2026:

| File prefix | Firmware | Test | Power | Backlight |
|---|---|---|---|---|
| 20261220-130106 | stock | short noise check | battery | on |
| 20261220-130227 | stock | short noise check | battery | off |
| 20261220-130430 | stock | short noise check | charger | off |
| 20261220-130555 | stock | short noise check | charger | on |
| 20261220-132059 | stock | slow presses of M , . - | charger | on |
| 20261220-150521 | diagnostic | slow presses of `,` | charger | on |
| 20261220-152433 | diagnostic + 20 µs settle | slow presses of `,` M J | charger | on |

The last two runs were done in the app's "free typing" mode. Their files say "taps" and "full tap test" in the name and header because of a labelling bug in the app, which has since been fixed.
