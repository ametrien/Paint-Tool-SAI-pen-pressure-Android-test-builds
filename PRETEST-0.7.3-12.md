# 0.7.3-pretest12: what is different from 0.7.3-pretest

Test build, published on the test-builds repo:
https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.3-pretest12

- versionCode 113, versionName `0.7.3-pretest12`. It is signed with the same key as 0.7.2 and the earlier test builds, so it installs over 0.7.2 and 0.7.3-pretest (or anything older) without uninstalling. There's no way back to 0.7.2 without uninstalling, though: Android doesn't install an older version over a newer one.
- Built from branch `safety-0.7.3` (commit 88c598c): 0.7.3-pretest (575fb3c) plus 9 commits. It is not in main.
- Everything from [0.7.3-pretest](PRETEST-0.7.3.md) is still in it. The numbers in between (pretest2 to pretest11) were never published; what they changed is below.

## The changes

### 1. SAI is asked to become active until it has done so (#14, #18)

**A correction first.** Since 0.7.2-pretest, these pages have said that Pen makes SAI the active window after it starts. On the author's tablet, the request at SAI's start never arrived:

- Pen asked once, 3 s after SAI's window came. The request goes to Pen's own DLL inside SAI.
- SAI loads that DLL last: 16 to 19 s after its window on a Galaxy Tab S6 Lite. How long it takes on other tablets isn't known.
- So nobody heard the request, and Pen still noted "SAI made active" in the report.

So for #14 and #18, this fix has most likely never been tried.

**Now:**

- Pen asks once a second, for up to 3 minutes, until the DLL's own log says that it's done. Only then does it note "SAI made active", and it adds which window was in front before.
- While another window of SAI's own is open (a question, a menu), it waits until that has closed.
- The time Pen is off the screen doesn't count.

Code: `WakeAsk.java`, `WakeWishes.java`, `SaiWake.java`. Tests: `WakeAskTest`, `WakeWishesTest`. Commit 88c598c.

### 2. SAI gets the focus back later on too (#14, #18)

If another window has had the focus for half a second, Pen makes SAI active again. If one of SAI's own questions is open, that gets the focus instead. It tries three times at most, until SAI has kept the focus for 10 s, so there's no fight over it. On a Galaxy Tab S6 Lite the focus came back in about 2 s.

Not covered: SAI in front that takes itself for inactive.

Code: `wh_lost_step` in `winhandler/protocol.h`, `winhandler.c`. Commits 067bf9a and 88c598c.

### 3. Freezes (#12, #21)

The cause still isn't known. What's new:

- **Freeze protection (experimental)**, on Pen's *Speed* screen, off by default. SAI works in several parts at once that hand work to each other. With this on, Box64 keeps the order of that more strictly (`STRONGMEM=1` with `WEAKBARRIER=1`). The missing order is a possible cause of the freezes, not a proven one. The price: on a Galaxy Tab S6 Lite, one step of a two-finger zoom takes 95 ms instead of 55. Pen lines aren't measured yet.
- **Pen notices a frozen SAI even while the pen keeps trying:** one part of SAI has kept a whole core busy for 30 s, and nothing the pen does shows. It then offers *Close SAI*.
- **The report says where in its code SAI got stuck**, as soon as the freeze is noticed.
- A message when the pen sends points for 20 s and SAI, nearly idle, takes none. Checked by tests only.

Code: `HandOver.java`, `StuckSai.java`, `FreezeLog.java`, `SilentSai.java`. Commits 4fd7ad5, d491344 and 067bf9a.

### 4. Exit lets SAI ask about unsaved work

*Exit* in the side menu and *Pen: licence and settings* now close SAI the way its red ✕ does: SAI asks whether to save, and Cancel leaves it open. Before, both ended SAI at once. Commit 3253680.

### 5. Smaller changes

- An error in one of Pen's own tasks no longer ends SAI. It's noted for the report.
- *Help → SAI's own error log* shows the errors SAI wrote down itself. They're in every report too, without paths and file names.
- The report page scrolls again (broken in 0.7.2 too).
- *Drawings* shows a preview for the .psd files SAI saves.
- Timelapse: frames are packed while SAI is open, in pauses. Before, hundreds of MB could pile up until Pen's next start.
- The *Starting SAI* screen no longer goes too early when you leave Pen while SAI loads.
- *Screen sharpness* has 1200 as a new choice on displays of 1400 lines and more (#15). The default stays. Checked by tests only.
- *Gestures → Two fingers move the canvas smoothly (experimental)* (#15): off by default.

## Who should test

| Who | What to do | What to send |
|---|---|---|
| **#14, #18**: SAI ignores every tap after it starts | Install over Pen, keep the licence, start SAI and wait until it has loaded | Whether SAI reacts now, and **either way** the report: *Help → Report a problem → SAI doesn't react to taps* |
| **#12, #21**: SAI freezes now and then | Turn on *Speed → Freeze protection (experimental)*, start SAI again and draw as usual | Whether it still freezes. If it does: wait for Pen's message, close SAI there, then send the report |
| **#15**: zooming and moving the canvas lags | Try *Screen sharpness* 1200, then *Two fingers move the canvas smoothly* | Which one helped, if any |
| **#19**: SAI lags after adding a licence | The steps in [PRETEST-0.7.3.md](PRETEST-0.7.3.md#who-should-test) | The same as there |

**Who doesn't need it:** if 0.7.2 works for you, wait for the next release.

Reports: through the [bug report page](https://www.ametrien.dev/bug-report).

## How to read the #14 and #18 answers

In the report, under *Start order*, the line of the last start has one of these:

| The report says | What it means |
|---|---|
| "SAI made active … (no window was in front)" or "(another window was in front)" | SAI was not the active window, and Pen made it so. If SAI reacts to taps now, this was the cause |
| "SAI made active … (its window was in front already)" | SAI's window was in front. If taps still do nothing, the cause is something else |
| "another window took the front back 3 times: SAI NOT active" | Something keeps taking the front from SAI |
| "SAI did not hear it in 180 s: SAI NOT made active" | Pen's DLL never answered inside SAI |
| "SAI too busy for it … SAI NOT made active" | The request arrived, but SAI was too busy to do it |

## What is not done

- **Change 1 hasn't been tried with SAI on a tablet yet.** It was checked on a Mac in Wine, with the real DLL and `winhandler.exe` and a small program in SAI's place that ignores taps while it isn't active. With the version before, it ignored every tap to the end. With this one, it took them as soon as it answered. All tests pass.
- 0.7.3-pretest11, the same build without change 1, ran on a Galaxy Tab S6 Lite.
- Whether an inactive SAI is the cause of #14 and #18 isn't known. It couldn't be reproduced.
- No fix for #19 yet, and no known cause for #12 and #21.
- Nothing is in main. The next release needs versionCode 114 or higher.
