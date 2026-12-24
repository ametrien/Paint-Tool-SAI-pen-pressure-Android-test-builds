# Which test build is for which issue

As of 2026-12-24 (0.7.3-pretest18). The open issues on the [main page](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/issues), and whether there is a test build for each one.

> [!IMPORTANT]
> **[Pen 0.7.2](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/releases/tag/v0.7.2) is out.** [0.7.3-pretest18](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.3-pretest18) is newer and installs over it, and over 0.7.3-pretest, 0.7.3-pretest12, 0.7.3-pretest14 and 0.7.3-pretest15. Every test build older than 0.7.2 can't go over 0.7.2: Android doesn't install an older version over a newer one. For the same reason, there's no way back from 0.7.3-pretest18 to 0.7.2 without uninstalling. Please don't uninstall Pen to try one: that deletes the licence and drawings saved on C:.

| Issue | What to use | What it does for this issue | Waiting for |
|---|---|---|---|
| [#12](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/issues/12) SAI sometimes freezes with one core or all of its cores stuck at 100% | [0.7.3-pretest18](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.3-pretest18) | A likely fix, which works by itself: SAI's parts now wait for each other in the right order. The report says whether it is in place, and where SAI got stuck if it still freezes | Whether SAI still freezes, either way, and reports made right after a freeze, through the [bug report page](https://www.ametrien.dev/bug-report) |
| [#14](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/issues/14) Nothing clicks in SAI after updating to One UI 9 (Galaxy Tab S11) | [0.7.3-pretest18](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.3-pretest18) | Keeps asking SAI to become the active window until SAI has done it, and gives SAI the focus back if it loses it later. Also brings a question SAI hid behind its window to the front. *Report a problem* shows which it was | Whether SAI reacts now and, either way, the report (*Help → Report a problem → SAI doesn't react to taps*) |
| [#15](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/issues/15) Two-finger zoom, pan and turn lag on some tablets | [0.7.3-pretest18](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.3-pretest18) | Two things to try: *Screen sharpness* 1200 (on displays of 1400 lines and more), and *Gestures → Two fingers move the canvas smoothly (experimental)*. *Report a problem* shows how the last gestures went | Which of them helps, if any |
| [#18](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/issues/18) 0.7.1: SAI 2 no longer reacts to taps | [0.7.3-pretest18](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.3-pretest18) | The same as for #14 | The same as for #14 |
| [#19](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/issues/19) Wacom Movink Pad: SAI is laggy after adding a licence, until you switch apps and back | [0.7.3-pretest18](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.3-pretest18) | Everything from 0.7.3-pretest: the logging that works (how long you were away, the app's CPU group and timer, SAI's pen counts) and steps that tell the possible causes apart. New: SAI is asked to become active until it has done so, which may help. No fix yet | Which step cured the lag, and the speed log + the report of that session (steps in [PRETEST-0.7.3.md](PRETEST-0.7.3.md)) |
| [#21](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/issues/21) SAI froze after switching from Marker to Brush: the canvas view moved and empty pixels appeared on the left | [0.7.3-pretest18](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.3-pretest18) | The same as for #12. It may be the same freeze | The same as for #12 |

What each test build changed, and why: [PRETEST-0.7.3-18.md](PRETEST-0.7.3-18.md), [PRETEST-0.7.3-15.md](PRETEST-0.7.3-15.md), [PRETEST-0.7.3-14.md](PRETEST-0.7.3-14.md), [PRETEST-0.7.3-12.md](PRETEST-0.7.3-12.md), [PRETEST-0.7.3.md](PRETEST-0.7.3.md), [PRETEST-0.7.2.md](PRETEST-0.7.2.md), [PRETEST-0.7.2-2.md](PRETEST-0.7.2-2.md), [PRETEST-0.7.2-3.md](PRETEST-0.7.2-3.md), [PRETEST-0.7.2-4.md](PRETEST-0.7.2-4.md).

**For any pen, tablet, keyboard or controller that doesn't work:** in 0.7.2, tap *Help → Report a problem* and pick *My pen, keyboard or controller doesn't work right in SAI*. It makes a short check first; send the report it gives you.

**New in 0.7.3-pretest18, not for an issue:** the size of SAI's buttons and text, set from Pen, and the canvas size of a drawing ([details](PRETEST-0.7.3-18.md)). Since 0.7.3-pretest15: pen tilt, for SAI's brushes that are set to Pen Direction ([details](PRETEST-0.7.3-15.md)).

## No fix yet

- **#12 and #21:** 0.7.3-pretest18 has a likely fix ([details](PRETEST-0.7.3-14.md)). It isn't confirmed yet.
- **#15:** two of the ideas in the issue are in 0.7.3-pretest18 to try: moving the canvas with Space + drag, and a 1200-line choice for *Screen sharpness*. Not built yet: faster processor cores while two fingers move the canvas.
- **#19:** a fix. It depends on what testers of 0.7.3-pretest or 0.7.3-pretest18 send.

## How they connect

- **#14 and #18** have two likely causes, and 0.7.3-pretest18 has a fix to try for both ([details](PRETEST-0.7.3-12.md)):
  - with a licence, SAI goes straight to its main window and is never made the active window, so it throws away clicks on the canvas;
  - SAI asks a question at start (for example "Aborted Works" after it was swiped away) that opens hidden behind its window, and SAI waits for the answer. Seen on the author's tablet on 2026-12-11.

  **If it still happens on 0.7.3-pretest18:** please send the report first, then try this: after SAI opens, press **Tab** a few times on the on-screen keys, then tap the canvas. If that doesn't help, hold four fingers, open the *Windows* tab and tap *Gather SAI's windows*.
- **#19** also starts after adding a licence, so it may be the same cause. 0.7.3-pretest18 deals with that one, and the steps in [PRETEST-0.7.3.md](PRETEST-0.7.3.md) tell it apart.
- **SAI that stopped reacting after an app switch** (the cursor moves, nothing clicks until the next switch) can be a bug fixed in [0.7.3-pretest18](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.3-pretest18) but not yet in a release: coming back to Pen could leave SAI paused. On 0.7.2, switch to another app and back once more.

## Solved

- **[#13](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/issues/13) Huawei MatePad 12 X: a grey dot at the start of each stroke.** Closed on 2026-12-17 without an answer from the reporter. A possible fix has been in [0.7.1](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/releases/tag/v0.7.1): *Pen → Pen pressure → More → Stroke start wait*, raised a little at a time until the dots are gone.
- **[#17](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/issues/17) XP-Pen Magic Drawing Pad: the pen does nothing in SAI.** Solved on 2026-12-17, no test build needed. The *Test a device* report from 0.7.2-pretest3 showed why: Android sends this tablet's pen to apps as a pen **and a mouse**, the way it sends a pen tablet plugged in by USB, and Winlator's setting *Capture pointer on external mouse* then takes the pen away from SAI. With the setting unticked, the pen draws in SAI with pressure (confirmed by a user with this tablet).

  **Since [0.7.2](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/releases/tag/v0.7.2), Pen checks this by itself.** If the tablet has a pen like this and the setting is on, *Start SAI* first asks for one touch with the pen (or *I only use my fingers*) and then offers *Fix it and start*. If the pen still gets taken while drawing, a card over SAI offers *Fix it*, *Show me how* or *Not now*.

  **To fix it by hand:** close SAI (*File > Exit*), then on Pen's screen tap *More → Winlator settings*, tap *☰ → Settings*, untick *Capture pointer on external mouse* and tap the blue *✓* at the bottom right to save. Close Pen completely (swipe it away from recent apps) and open it again.

## Older test builds

[0.7.1-pretest](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.1-pretest), [0.7.1-pretest2](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.1-pretest2) and [0.7.1-pretest3](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.1-pretest3): everything in them is in [0.7.1](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/releases/tag/v0.7.1).

[0.7.2-pretest](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.2-pretest), [0.7.2-pretest2](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.2-pretest2) and [0.7.2-pretest3](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.2-pretest3): everything in them is in [0.7.2](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/releases/tag/v0.7.2). [0.7.2-pretest4](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.2-pretest4): its two changes are in 0.7.3-pretest18, which installs over 0.7.2.

[0.7.3-pretest](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.3-pretest), [0.7.3-pretest12](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.3-pretest12), [0.7.3-pretest14](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.3-pretest14) and [0.7.3-pretest15](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.3-pretest15): everything in them is in 0.7.3-pretest18, which installs over them. Only *Freeze protection (experimental)* is gone, the likely fix for #12 and #21 takes its place.

There's no need to install any of these older ones now. To install a test build: see the [README](README.md). Install it over Pen; don't uninstall first.
