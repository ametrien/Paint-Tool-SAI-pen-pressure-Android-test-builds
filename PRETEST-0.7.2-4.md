# 0.7.2-pretest4: what is different from 0.7.2-pretest3

Test build, published on the test-builds repo:
https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.2-pretest4

- versionCode 82, versionName `0.7.2-pretest4`. It is signed with the same key as 0.7.1 and the earlier test builds, so it installs over any of them without uninstalling.
- Built from branch `pretest-0.7.2-4` (commit 9a068ba): 0.7.2-pretest3 (c6cf12a) plus 3 commits. It is not in main.
- Everything from [0.7.2-pretest](PRETEST-0.7.2.md), [0.7.2-pretest2](PRETEST-0.7.2-2.md) and [0.7.2-pretest3](PRETEST-0.7.2-3.md) is still in it.

## The changes

### 1. SAI no longer stays paused after an app switch

**What:** when you leave Pen, it pauses every Wine process (SAI among them), and when you come back it lets them run again. To find them, it reads the list of running processes. If one process could not be read, the whole list came back empty. That happens when a short-lived process ends between the listing and the read, for example the `taskset` Pen runs about once a second to keep SAI on the fast cores.

- Empty list when you leave: nothing was paused (harmless).
- Empty list when you come back: nothing was let run again. **SAI stayed paused until the next switch.** The cursor still moves (Pen draws it), but SAI doesn't react to the pen, taps, hover or keys, and *Exit SAI* does nothing either, because winhandler is paused too.

Now a process that can't be read is skipped, and the rest are still paused and continued.

**Why it matters:** it's rare (the race window is small), but it looks exactly like "SAI doesn't react", so it may be behind some of those reports.

Code: `ProcessHelper.getChildProcesses` in Winlator's patch. Test: `ProcessHelperTest` (a fake `/proc` with a process that disappears). Commit dcac9d0.

### 2. The app-switch lines in the speed log read what they claim (#19)

**What:** 0.7.2-pretest added a line to the speed log at SAI's start, when Pen leaves the screen and 1 s after it comes back. In this build:

- **The app's timer slack** is read by the logging thread from its own file. Before, it read another thread's file, which Android doesn't allow, so it always said "?". SAI's timer slack is no longer in the line: it can't be read from Pen, and it doesn't change after Wine starts.
- **The cpu controller's group** next to the cpuset (`cpu /top-app`, or `schedtune` on older kernels). That group carries the boost and the big-core preference; the cpuset alone can read the same both times.
- **Our DLL's pen counts** (from `C:\wt_status.txt`): whether SAI's tablet is open, how many pen packets were posted to SAI and how many SAI took.
- **How long the app was away**, for example "app back on the screen after 42 s away".

Code: `AppSwitch.java`. Test: `AppSwitchTest`. Commit da8e3d4.

### 3. What's new

One new line on top, in English, Japanese, Russian and Chinese: the freeze after an app switch is fixed.

## Who should test

| Who | What to do | What to send |
|---|---|---|
| **#19**: SAI lags after adding a licence, better after an app switch | Install over Pen, keep the licence. If it still lags, try in order: pen away 40 s; notification shade down and up; four fingers → *Windows* → *Bring SAI back to the whole screen*; only then an app switch | Which step cured it, how long the switch took, and the speed log + *Report a problem → Copy* of that session |
| Anyone whose SAI **stopped reacting after an app switch** | Use it as usual | Whether it still happens |
| **#14, #18** | As for 0.7.2-pretest2: everything from it is in here | As for 0.7.2-pretest2 |

**Who doesn't need it:** if 0.7.1 works for you, wait for the next release.

## How to read the #19 answers

- **No lag at all:** most likely the same cause as #14/#18 (a licensed SAI starting inactive), fixed at start since 0.7.2-pretest.
- ***Bring SAI back* cures it:** activation or window size.
- **Waiting 40 s cures it, and the log says SAI got every core:** Pen's all-cores step.
- **The shade cures it:** focus or pointer capture.
- **Only a real switch cures it:** compare the strokes in the speed log before "app left the screen" and after "1 s after coming back". If only *input* gets faster, it's Pen's own threads (the cpu group in the switch lines should change too). If *frame* or *to glass* gets faster, it's the drawing surface or the display. If *SAI* gets faster, look at the pen counts.

## What is not done

- Not tried on a tablet yet. The process-scan fix and the new log lines are covered by JVM tests.
- No fix for #19 itself yet: it depends on what testers send.
- Nothing is in main. If testers confirm, these commits go into the next release, which needs versionCode 83 or higher.
