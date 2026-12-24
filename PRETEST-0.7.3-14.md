# 0.7.3-pretest14: what is different from 0.7.3-pretest12

Test build, published on the test-builds repo:
https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.3-pretest14

- versionCode 115, versionName `0.7.3-pretest14`. It is signed with the same key as 0.7.2 and the earlier test builds, so it installs over them without uninstalling. There's no way back to an older version without uninstalling.
- The source of this build is attached to it, with the source of the changed `wintab32.dll` in `wintab-src/`. It is not in main.
- Everything from [0.7.3-pretest12](PRETEST-0.7.3-12.md) is still in it, except Freeze protection. pretest13 was never published.

## The changes

### 1. A likely fix for SAI freezing (#12, #21)

**What went wrong:** SAI splits its work between several threads. They meet in one small function, wait there for each other, and then read what to do next. A PC's processor keeps those reads in order. An ARM processor may not, and nothing in SAI's newer builds makes it. A thread could then read an old value, go on to the wrong place and wait there forever.

**What it does:** Pen's own `wintab32.dll`, which runs inside SAI, adds the one missing instruction (`LFENCE`) at the end of that function. Box64 turns it into a barrier that keeps the reads in order. This is done in memory each time SAI starts. SAI's files aren't changed.

**Which SAI versions:** Pen searches for the function and doesn't go by the version number.

| SAI | What Pen does |
|---|---|
| 2026.10.19, 11.20, 12.01, 12.06 | Adds the instruction |
| 2026.07.02b | Nothing: its wait is safe as it is |
| Others, 2026.12.16 and 12.21 too | Not checked. If the function is the same, the instruction is added. If Pen doesn't recognise it, SAI is left alone and the report says so |

**What was measured**, with SAI's own function in a test program, through Pen's Box64, on a Galaxy Tab S6 Lite:

| | 2 threads, 50 s | 4 threads, 35 s |
|---|---|---|
| 2026.12.01 as it is | 3 freezes | 20 freezes |
| 2026.12.01 with the instruction | 0 | 0 |
| 2026.07.02b as it is | 0 | 0 |

Code: `wtc_find_barrier` in `wintab-src/wintab_core.h`, `install_barrier_fix` in `wintab-src/wintab32.c`, `FreezeFix.java`. Tests: `test_wintab_core.c`, `FreezeFixTest`.

### 2. Freeze protection (experimental) is removed

Change 1 takes its place. If it was on, it no longer does anything, so it no longer slows zooming either.

### 3. The report says whether the fix is in place

| *Freeze fix in SAI* | What it means |
|---|---|
| in place | The instruction was added. A freeze now has another cause |
| not needed for this SAI | This SAI waits safely by itself |
| NOT in place, this SAI build is not known | Pen didn't recognise the function. Please send me the report |
| NOT in place, SAI's code could not be changed | Please send me the report |

The same words are in the record of each freeze.

## Who should test

| Who | What to do | What to send |
|---|---|---|
| **#12, #21**: SAI freezes now and then | Install over Pen and draw as usual | Whether it still freezes, **either way**. If it does: wait for Pen's message, close SAI there, then send the report |
| **#14, #18, #15, #19** | The steps in [PRETEST-0.7.3-12.md](PRETEST-0.7.3-12.md#who-should-test) | The same as there |

**Who doesn't need it:** if 0.7.2 works for you, wait for the next release.

Reports: through the [bug report page](https://www.ametrien.dev/bug-report).

## What is not done

- Whether this is what froze SAI in #12 and #21 isn't confirmed. The test program shows that the function can freeze this way, not that every freeze was this one.
- On a Galaxy Tab S6 Lite, SAI 2026.12.01 starts and runs with the fix in place. Other tablets haven't been tried.
- Nothing is in main. The next release needs versionCode 116 or higher.
