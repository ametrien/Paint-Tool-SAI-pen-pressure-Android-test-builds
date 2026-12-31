# 0.7.9-pretest1: what is different from 0.7.8

Test build, published on the test-builds repo:
https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.9-pretest1

- versionCode 144, versionName `0.7.9-pretest1`. It is signed with the same key as 0.7.8, so it installs over it without uninstalling. There's no way back to an older version without uninstalling.
- The source of this build is attached to it, with the source of `wintab32.dll` in `wintab-src/` (the same DLL as in 0.7.8). It is not in main.

## The changes

### 1. Rotating with two fingers starts more easily

Two fingers can zoom, move or rotate the canvas, and Pen decides which after they have moved a little. On a Galaxy Tab S11 Ultra, trying to rotate often zoomed or moved the canvas instead.

| | 0.7.8 | 0.7.9-pretest1 |
|---|---|---|
| How far you turned | counts the way of one fingertip, while a pinch counts both | counts nearly both |
| When Pen decides | as soon as the fingers have gone 30 pixels | the same if it's clear, up to 90 pixels if it isn't |
| A wrong start | stays wrong until you lift your fingers | can still change, as long as the canvas hasn't moved yet |
| A quick move | could look like a pinch, because Pen read one finger after the other | Pen reads both fingers together |

### 2. New settings for it

*Gestures → Two fingers: zoom, move, rotate → How easily each one starts*:

- *Zoom*, *Move the canvas* and *Rotate the canvas*: 20% to 300%. The higher, the easier it starts.
- *How long Pen waits to be sure*: 70% to 300%.

*Zoom speed* now also says how far the fingers have to spread for one zoom step.

Code: `TwoFingerGesture.java`, `TwoFingerWays.java`, `GesturesSettings.java`, and `TouchpadView` in `patches/winlator.patch`. Tests: `TwoFingerGestureTest`, `TwoFingerWaysTest`.

## How to try it

1. Save your drawing, close SAI (File > Exit) and install over Pen.
2. In SAI, check that *Other > Options > Pen Tablet* is set to **Use WinTab API**.
3. Rotate the canvas with two fingers a few times, the way you always do. Then zoom and move it.
4. If rotating is still hard to start, set *Rotate the canvas* to 130%. If the canvas rotates when you only want to zoom, set it to 80%.

## What was checked

- All tests of the app pass (1,678).
- With made-up finger movements on a computer, about 80 of 100 turns came out right. In 0.7.8 it was about 40.

## What is not done

- **It's a guess.** I don't have a device with this problem, and nobody has used this build on a tablet yet.
- A pinch that also twists a lot now rotates the canvas a little more often: about 6 times in 100 with the made-up movements, 3 in 0.7.8.
- Zoom still goes in steps.
- The Japanese, Russian and Chinese texts of the new settings haven't been read by a native speaker.
- Nothing is in main. The next release needs versionCode 145 or higher.
