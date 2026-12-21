# 0.7.3-pretest: what is different from 0.7.2

Test build, published on the test-builds repo:
https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.3-pretest

- versionCode 102, versionName `0.7.3-pretest`. It is signed with the same key as 0.7.2 and the earlier test builds, so it installs over 0.7.2 (or anything older) without uninstalling.
- Built from branch `pretest-0.7.3` (commit 575fb3c): [0.7.2](https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android/releases/tag/v0.7.2) plus 3 commits. It is not in main.
- The two changes are the same as in [0.7.2-pretest4](PRETEST-0.7.2-4.md). Everything else from the earlier test builds is already in 0.7.2. Hand pan (two fingers move the canvas with Space + drag, #15) is **not** in it.

## The changes

### 1. SAI no longer stays paused after an app switch

When you leave Pen, it pauses every Wine process (SAI among them), and when you come back it lets them run again. To find them, it reads the list of running processes. If one process could not be read, the whole list came back empty. That happens when a short-lived process ends between the listing and the read, for example the `taskset` Pen runs about once a second to keep SAI on the fast cores.

- Empty list when you leave: nothing was paused (harmless).
- Empty list when you come back: nothing was let run again. **SAI stayed paused until the next switch.** The cursor still moves (Pen draws it), but SAI doesn't react to the pen, taps, hover or keys, and *Exit SAI* does nothing either, because winhandler is paused too.

Now a process that can't be read is skipped, and the rest are still paused and continued.

It's rare (the race window is small), but it looks exactly like "SAI doesn't react", so it may be behind some of those reports.

Code: `ProcessHelper.getChildProcesses` in Winlator's patch. Test: `ProcessHelperTest` (a fake `/proc` with a process that disappears). Commit 14c6b76.

### 2. The app-switch lines in the speed log read what they claim (#19)

0.7.2 writes a line to the speed log at SAI's start, when Pen leaves the screen and 1 s after it comes back. In this build:

- **The app's timer slack** is read by the logging thread from its own file. Before, it read another thread's file, which Android doesn't allow, so it always said "?".
- **The cpu controller's group** next to the cpuset (`cpu /top-app`, or `schedtune` on older kernels).
- **Our DLL's pen counts:** whether SAI's tablet is open, how many pen packets were posted to SAI and how many SAI took.
- **How long the app was away**, for example "app back on the screen after 42 s away".

Code: `AppSwitch.java`. Test: `AppSwitchTest`. Commit 238e34b.

### 3. What's new

One new line on top of 0.7.2's, in English, Japanese, Russian and Chinese: the freeze after an app switch is fixed.

## Who should test

| Who | What to do | What to send |
|---|---|---|
| **#19**: SAI lags after adding a licence, better after an app switch | Install over Pen, keep the licence. If it still lags, try in order: pen away 40 s; notification shade down and up; four fingers → *Windows* → *Bring SAI back to the whole screen*; only then an app switch | Which step cured it, how long the switch took, and the speed log + *Help → Report a problem → Copy* of that session |
| Anyone whose SAI **stopped reacting after an app switch** | Use it as usual | Whether it still happens |

**Who doesn't need it:** if 0.7.2 works for you, wait for the next release.

Reports: through the [bug report page](https://www.ametrien.dev/bug-report). How to read the #19 answers: see [PRETEST-0.7.2-4.md](PRETEST-0.7.2-4.md#how-to-read-the-19-answers).

## What is not done

- Not tried on a tablet yet. The process-scan fix and the new log lines are covered by JVM tests, and all tests pass on this build.
- No fix for #19 itself yet: it depends on what testers send.
- Nothing is in main. If testers confirm, these commits go into the next release, which needs versionCode 103 or higher.
