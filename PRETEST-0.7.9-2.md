# 0.7.9-pretest2: what is different from 0.7.9-pretest1

Test build, published on the test-builds repo:
https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.9-pretest2

- versionCode 145, versionName `0.7.9-pretest2`. It is signed with the same key as 0.7.8, so it installs over 0.7.8 and 0.7.9-pretest1 without uninstalling. There's no way back to an older version without uninstalling.
- The source of this build is attached to it, with the source of `wintab32.dll` in `wintab-src/` (the same DLL as in 0.7.8). It is not in main.
- What 0.7.9-pretest1 changed is in here too: [PRETEST-0.7.9-1.md](PRETEST-0.7.9-1.md).

## The changes

### 1. A gesture can change while your fingers are down

| | 0.7.9-pretest1 | 0.7.9-pretest2 |
|---|---|---|
| A wrong start | stayed wrong once the canvas had moved | Pen undoes it and does the right one |
| Zoom, then rotate, without lifting | the canvas only zoomed | it zooms, then rotates. The same goes for any two of zoom, move and rotate |

*Gestures → Two fingers: zoom, move, rotate → If your fingers go on to do something else* sets this. *It stays what it began as* is how it was before. If you had already chosen something there, it is kept.

### 2. The canvas rotates as far as your fingers do

SAI2 rotates the canvas around the middle of its window. Pen moved the cursor around your fingers instead, so away from the middle the canvas could rotate too little, too much or the wrong way. Now Pen goes around the middle of the canvas window. This was seen with SAI2 on a computer.

### 3. A setting that brings back the feel of 0.7.8

*Gestures → Two fingers: zoom, move, rotate → Feel → As up to 0.7.8*. Two fingers then work exactly as they did in 0.7.8. The percentages are not used with it.

Code: `TwoFingerGesture.java`, `TwoFingerGesture078.java`, `TwoFingerWays.java`, `GesturesSettings.java`, `CanvasTap.java`, `winhandler/`, and `TouchpadView` in `patches/winlator.patch`. Tests: `TwoFingerChangeTest`, `TwoFingerGesture078Test`, `TwoFingerGestureTest`, `TwoFingerWaysTest`.

## How to try it

1. Save your drawing, close SAI (File > Exit) and install over Pen.
2. Rotate the canvas with your fingers near a corner of it. Does it go as far as your fingers do?
3. Zoom, and then rotate without lifting your fingers.
4. If you liked it better before, set *Feel* to *As up to 0.7.8*.

## What was checked

- All tests of the app pass (1,701, of which 4 are skipped).
- 31 real gestures, recorded on a Galaxy Tab S6 Lite and played back on a computer, all came out right. With 0.7.8 it was 19, with 0.7.9-pretest1 it was 20.
- With untidy made-up finger movements, about 92 of 100 turns came out right (0.7.9-pretest1: 80, 0.7.8: 37). About 3 in 100 pinches rotated the canvas by mistake, as in 0.7.8.

## What is not done

- **Nobody has used this build on a tablet yet.** The numbers are from a computer.
- Changing from zoom to rotate, or from move to rotate, without lifting is still missed about 2 times in 10.
- Zoom still goes in steps.
- The Japanese, Russian and Chinese texts of the new settings haven't been read by a native speaker.
- Nothing is in main. The next release needs versionCode 146 or higher.
