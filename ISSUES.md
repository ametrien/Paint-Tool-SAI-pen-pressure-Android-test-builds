# Which test build is for which issue

As of 2026-12-14. The open issues on the [main page](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/issues), and whether there is a test build for each one.

| Issue | Test build | What it does for this issue | Waiting for |
|---|---|---|---|
| [#13](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/issues/13) Huawei MatePad 12 X: a grey dot at the start of each stroke | None needed, it's in [0.7.1](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/releases/tag/v0.7.1) | Possible fix: *Pen pressure → More → Stroke start wait*. Off unless you raise it | The lowest value where the dot is gone, or that even 80 ms doesn't help |
| [#14](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/issues/14) Nothing clicks in SAI after updating to One UI 9 (Galaxy Tab S11) | [0.7.2-pretest2](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.2-pretest2) or [0.7.2-pretest3](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.2-pretest3) | Possible fixes for both likely causes: makes SAI the active window after it starts, and brings a question SAI hid behind its window to the front. *Report a problem* shows which it was | Whether SAI reacts now, or the report text |
| [#15](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/issues/15) Two-finger zoom, pan and turn lag on some tablets | None | Only logging, in [0.7.1](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/releases/tag/v0.7.1): *Report a problem* shows how the last gestures went | A fix to be built |
| [#17](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/issues/17) XP-Pen Magic Drawing Pad: the pen does nothing in SAI | [0.7.2-pretest3](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.2-pretest3) | *More → Test a device* shows how Android reports this tablet's pen: as a pen, a finger or a mouse, and with or without pressure | The *Test a device* report |
| [#18](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/issues/18) 0.7.1: SAI 2 no longer reacts to taps | [0.7.2-pretest2](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.2-pretest2) or [0.7.2-pretest3](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.2-pretest3) | Possible fixes: the same as for #14 | Whether SAI reacts now, or the report text |
| [#19](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/issues/19) Wacom Movink Pad: SAI is laggy after adding a licence, until you switch apps and back | [0.7.2-pretest](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.2-pretest) or [0.7.2-pretest2](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.2-pretest2) | Only logging: the speed log notes each switch away from the app and back. No fix yet | A speed log from a session that lagged and got better after a switch |

What 0.7.2-pretest changes, and why: [PRETEST-0.7.2.md](PRETEST-0.7.2.md). What 0.7.2-pretest2 adds: [PRETEST-0.7.2-2.md](PRETEST-0.7.2-2.md). What 0.7.2-pretest3 adds: [PRETEST-0.7.2-3.md](PRETEST-0.7.2-3.md).

**For any pen, tablet, keyboard or controller that doesn't work:** 0.7.2-pretest3 has *More → Test a device*. Go through its steps and send the *Copy report* text.

## Not built yet

- **#15:** none of the ideas in the issue: panning with Space + drag, a 1200-line choice for *Screen sharpness*, faster processor cores while two fingers move the canvas.
- **#19:** a fix. It depends on what the speed log shows.

## How they connect

- **#14 and #18** have two likely causes, and 0.7.2-pretest2 deals with both:
  - with a licence, SAI goes straight to its main window and is never made the active window, so it throws away clicks on the canvas;
  - SAI asks a question at start (for example "Aborted Works" after it was swiped away) that opens hidden behind its window, and SAI waits for the answer. Seen on the author's tablet on 2026-12-11.

  **Until it's fixed:** after SAI opens, press **Tab** a few times on the on-screen keys, then tap the canvas. If that doesn't help, try *Bring SAI back to the whole screen*: in 0.7.2-pretest2 it also brings out a hidden question.
- **#19** also starts after adding a licence, so it may be related. 0.7.2-pretest logs it.
- **#17** doesn't have the cause of #16: the fix for #16 (in 0.7.1-pretest2 and 0.7.1) changed nothing on this tablet.
- **#13 and #17:** *Test a device* in 0.7.2-pretest3 would also show whether the #13 tablet's pen hovers.

## Older test builds

[0.7.1-pretest](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.1-pretest), [0.7.1-pretest2](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.1-pretest2) and [0.7.1-pretest3](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.1-pretest3): everything in them is in [0.7.1](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/releases/tag/v0.7.1). There's no need to install them now.

To install a test build: see the [README](README.md). Install it over Pen; don't uninstall first.
