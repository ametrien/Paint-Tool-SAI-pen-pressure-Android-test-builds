# 0.7.2-pretest: what is different from 0.7.1

Test build, published 2026-12-10 on the test-builds repo:
https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.2-pretest

- versionCode 79, versionName `0.7.2-pretest`. It is signed with the same key as 0.7.1, so it installs over 0.7.1 without uninstalling.
- Built from branch `report-18-19` (commit 59c76d4), which is 0.7.1 (c4fc989) plus 5 commits. It is not in main.

## The changes

### 1. SAI is made active after it starts (#18, #14)

**What:** Pen now asks our pen DLL inside SAI to make SAI the active window:

- 3 s after SAI's main window appears, and once more 5 s later if it couldn't the first time;
- 1 s after a window of Wine's desktop shows up after SAI's window;
- when you use *Bring SAI back to the whole screen* (the gesture or the on-screen key).

It never does this while another SAI window is open, such as the licence question, "save changes?" or a menu, because the main window would then cover it. It also doesn't do it every time you come back to the app, because that would take the keyboard focus away from a SAI text field you were typing in.

Code: `SaiWake.java` (new), `DesktopWatch.java`, `SaiPenRequests.bringBackSai`. Commit a0ef1c7.

**Why:**

- **How SAI behaves.** SAI keeps its own "I am active" flag, which only Windows' activation messages turn on. While the flag is off, SAI treats every click on the canvas as a click that only activates the window, and throws it away. The cursor still follows the pen, but nothing clicks. The Mac version found and fixed this (Mac issue #2).
- **Where the fix lives.** The fix is a "wake" built into our DLL (`win32_wake`, on by default, the same DLL Android uses). The Mac app asks for it every time SAI comes to the front. The Android app never asked.
- **Why the licence matters.** Without a licence, or with a wrong one, SAI first shows a window about it, and the tap that closes that window makes SAI active. With a valid licence, SAI goes straight to its main window and has to become active by itself. Wine's desktop showing up after SAI (the start order seen in #14) can keep the active window away from SAI.
- **How that matches the reports:**
  - #14: the Galaxy Tab S11 with a licence doesn't react, while the same models in Samsung's test lab without a licence work.
  - #18: the user went back to 0.7.0, which needed an uninstall, and that removed the licence file. After that it worked.

**How sure:** this is the most likely cause, not a proven one. It fits the three reports, but no user has confirmed it yet. What is certain: the Android app never asked for the wake, and SAI throws away canvas clicks while it is inactive.

### 2. Report a problem shows whether SAI was inactive (#18, #14)

**What:**

- *More → Report a problem* has a new section with the last 12 lines of the DLL's own wake log (`C:\wt_wakelog.txt`).
- Each line records which window was active just before SAI was made active (`fgBefore`). If it was another window, SAI really was inactive.
- The "Start order" lines also say what Pen did at each moment, for example "SAI made active" or "another SAI window is open, SAI left as it is".

Code: `SaiLauncherActivity.java`, `SaiWake.lastLines`. Commit 70f08b2.

**Why:** so a single report from a tester proves the cause or rules it out.

### 3. The speed log notes app switches (#19)

**What:**

- With speed logs on (the default), the log gets a line:
  - when the app leaves the screen;
  - when it comes back;
  - 1 s after it comes back;
  - 1 s after SAI's window first appears.
- Each line gives the display's refresh rate and, for both the app and SAI, the CPU group (cpuset) and the timer setting (timer slack).

Code: `AppSwitch.java` (new), `ResumeCover.java`, `DesktopWatch.java`. Commit 3c88087.

**Why:**

- The Wacom Movink Pad user's SAI lags after a licence is added, until they switch to another app and back.
- Nothing is fixed for this yet. A switch changes several things at once: SAI is paused and resumed, the drawing surface is rebuilt, and Android may change the display rate and the app's CPU group. SAI's own process keeps the CPU group it had when it started, so it may run on slow cores.
- The log shows which of these changes, before and after the switch.

### 4. The zoom log keeps its earlier lines

**What:** the zoom log file was overwritten on every two-finger gesture, so only the last one was kept. Now new lines are added to the file.

Code: `PinchLogs.java`. Commit 3c88087.

**Why:** a bug found while adding change 3. Zoom-lag reports (#15) need more than one gesture.

### 5. What's new

Three new lines, in English, Japanese, Russian and Chinese:

- if SAI ignores taps, try this version, or send the report;
- *Bring SAI back* now also makes SAI active;
- for lag until a switch, send a speed log.

Commit 59c76d4.

## Who should test

| Who | What to do | What to send |
|---|---|---|
| **#18** (the X user @op_nkmf), and anyone whose SAI ignores taps since 0.7.1 | Install over 0.7.1, don't uninstall. Start SAI **with the licence**, several times. | Whether SAI reacts. If it doesn't: the *Report a problem* text, and whether SAI's menu row (File, Edit, …) still works. |
| **#14** (Galaxy Tab S11, One UI 9, with a licence) | The same. | The same. |
| **#19** (Wacom Movink Pad), and anyone whose lag goes away after switching apps | Draw until it lags, switch to another app and back, draw again. | The speed log from that session (Documents → SAI Pen logs). |
| **The owner's tablet** (with a licence) | Start SAI several times, and use *Bring SAI back* while typing in a SAI text field. | Check nothing got worse: the licence question isn't hidden, and the keyboard focus isn't lost. |
| **Anyone without a licence** | Start SAI and close the licence window as usual. | Only if something got worse: the licence window should stay on top. |

**Who doesn't need it:** if 0.7.1 works for you, wait for the next release.

## What is not done

- Not yet run on a real tablet.
- The check for the owner's real licence number was not run against this APK. The other leak and licence checks passed.
- Nothing is in main. If testers confirm, commits a0ef1c7, 70f08b2 and 3c88087 go into the next release, which needs versionCode 80 or higher.
