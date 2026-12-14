# 0.7.2-pretest3: what is different from 0.7.2-pretest2

Test build, published on the test-builds repo:
https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.2-pretest3

- versionCode 81, versionName `0.7.2-pretest3`. It is signed with the same key as 0.7.1 and the earlier test builds, so it installs over any of them without uninstalling.
- Built from branch `pretest-0.7.2-3` (commit c6cf12a): 0.7.2-pretest2 (4226798) plus 6 commits. It is not in main.
- Everything from [0.7.2-pretest](PRETEST-0.7.2.md) and [0.7.2-pretest2](PRETEST-0.7.2-2.md) is still in it.

## The changes

### 1. More → Test a device (#17, and any device that doesn't work)

**What:** a screen to go through when a pen, drawing tablet, keyboard or controller doesn't work right in SAI. At the end, *Copy report* copies a text to send.

- **The devices.**
  - Every input device the tablet knows, the device you plugged in or connected by Bluetooth first.
  - For each: where it is connected (Bluetooth, plugged in or wireless, built in, virtual), what the tablet takes it for (pen, touchscreen, mouse, touchpad, typing keyboard, controller), and, for a pen, whether it has pressure.
  - The report also has the raw facts: name, vendor and product number, Android's input sources, keyboard type and axes. No serial numbers, no Bluetooth addresses.
- **The grey area.** It draws what touches it, as thick as it is pressed and in its colour: blue pen, purple pen button held, red eraser end, grey finger, yellow mouse. A ring follows a pen in the air. The corner says what is touching right now. *Clear* wipes it; nothing fades or clears by itself, so a screenshot shows everything.
- **Everything else** that comes in on this screen is listed too: hovers, pen and mouse buttons, the mouse wheel, keys, controller buttons and sticks.
  - Each line says **where Pen would send it in SAI**: as the pen, as a finger, as a mouse (a mouse's touch-down is dropped, so it doesn't click), as a key to SAI, to a controller's Gestures row, or nowhere.
  - These answers come from the same checks the real input path uses, so they can't drift apart. JVM tests pin them.
- **Seven steps, as tabs:** draw, hover, pen buttons, eraser, finger, keys, anything else. Each one can be tapped; *Next step* and *Back* move along. *Nothing showed up* marks a press that produced nothing.
- **The report starts with a summary:**
  - first, the most important finding: whether any touch came as a pen at all, whether the pen's pressure ever changed, whether the pen ever hovered;
  - then one line per step, in counts;
  - then the steps that weren't done.
- **Privacy:** key names only (SPACE, Z), never what is typed. Nothing is sent or kept: the text is copied or shared only when the person taps the button.

In English, Japanese, Russian and Chinese; the report itself is in English.

Example summary lines:

```
The pen came as a pen, pressure 0.03 to 0.56.
step 1 (draw a line with the pen): 25 pen touches, pressure 0.03 to 0.56, 40 pen in the air, 3 finger touches
```

and, for a pen Android reports as a finger:

```
! No touch came as a pen (stylus or eraser) in any step: every touch was a finger or something else, so SAI cannot get pressure.
```

Code: `DeviceTest.java` (the logic and the text, no Android types), `DeviceTestDialog.java` (the screen), `Keyboard.isMappedKey` in Winlator's patch. Tests: `DeviceTestTest.java` (30 tests). Commits 8770c4f, 7220849, 3545888, c6cf12a.

**Why:**

- **#17** (XP-Pen Magic Drawing Pad, the pen does nothing in SAI) stayed open because nothing showed how Android reports that pen. Pen takes a touch for the pen only when Android calls it a stylus or eraser. A pen reported as a finger, or as a mouse, never draws with pressure. This screen shows which it is, at once: the line is grey instead of blue.
- **A keyboard report** (Galaxy Tab S10 FE+ with a Bluetooth keyboard: Space does nothing, Ctrl+Z needs several presses or the pen moved away). The *Keys* step shows whether the keys reach Pen at all and whether Pen sends them on to SAI. If they do, the cause is further on, between Pen and SAI.
- Report a problem had nothing on input.

### 2. The pen's eraser end works in Gestures

**What:** *Gestures → Pen's eraser end* now does what the row says. Before, the row did nothing: the eraser end always drew, whatever was set.

**Why:** the pen's touch event never said it came from the eraser end, so the Gestures code never saw it. A JVM test now checks how the eraser end and the side buttons are read.

Code: `PenInput.isEraserTool`, `sideButtonIn`, `secondButtonIn`; `TouchpadView.PenEvent.eraser()` in Winlator's patch. Commit 8770c4f.

### 3. What's new

Two new lines on top of 0.7.2-pretest2's four, in English, Japanese, Russian and Chinese: the *Test a device* screen and the eraser end.

## Who should test

| Who | What to do | What to send |
|---|---|---|
| **#17** (XP-Pen Magic Drawing Pad) and anyone whose pen does nothing in SAI | *More → Test a device*, all steps | The *Copy report* text |
| Anyone with **keys that don't work or need several presses** | *Test a device*, the *Keys* step | The *Copy report* text |
| Anyone with a pen that has an **eraser end** | *Gestures → Pen's eraser end*, set it to something other than draw | Whether it does it now |
| **#14, #18** | As for 0.7.2-pretest2: everything from it is in here | As for 0.7.2-pretest2 |

**Who doesn't need it:** if 0.7.1 works for you, wait for the next release.

## What is not done

- *Test a device* was tried on the author's tablet (Galaxy Tab S6 Lite, S Pen, one side button), not yet with an outside pen, keyboard or controller.
- Whether a device came by Bluetooth: Android shows it only from Android 14, and may refuse to say. Then the device is shown as "plugged in or wireless", which is still true.
- Nothing is in main. If testers confirm, these commits go into the next release, which needs versionCode 82 or higher.
