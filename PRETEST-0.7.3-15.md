# 0.7.3-pretest15: what is different from 0.7.3-pretest14

Test build, published on the test-builds repo:
https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.3-pretest15

- versionCode 116, versionName `0.7.3-pretest15`. It is signed with the same key as 0.7.2 and the earlier test builds, so it installs over them without uninstalling. There's no way back to an older version without uninstalling.
- The source of this build is attached to it, with the source of the changed `wintab32.dll` in `wintab-src/`. It is not in main.
- Everything from [0.7.3-pretest14](PRETEST-0.7.3-14.md) is still in it, the freeze fix too.

## The change: pen tilt

SAI can turn some brushes to the side your pen leans to. In SAI this is called **Pen Direction**. Until now Pen sent SAI the same direction all the time, so these brushes never turned. Now it sends the real one with every point.

| Brush | What to set in SAI |
|---|---|
| Brushes with the shape Bristle, Flat Bristle or Flat Face (for example Chalk, Oil and Gouache in the *Artistic* tab) | **Direction**: Pen Direction |
| Scatter brushes | **Angle Control**: Pen Direction |

- Plain round brushes look the same as before, and so does every brush that isn't set to Pen Direction.
- SAI doesn't use how far the pen leans. Leaning it more doesn't make the line wider or lighter.
- The switch is **Pen tilt**, on the *Pen* page of Pen's start screen: at the end of the pressure settings, under *Back to default*. Over SAI, hold four fingers still and open the *Pen* tab. It is on at first.
- The pen has to report tilt, like the S Pen. With other pens nothing changes.

Code: `PenDirection.java`, `PenInput.java`, `PenWire.java` (an 11th field in the pen line), and `wtc_azimuth` in `wintab-src/wintab_core.h`. The app and `wintab32.dll` belong together.

## How to try it

1. Close SAI (File > Exit) and install over Pen.
2. In SAI make a new canvas, open the **Artistic** tab above the tools and pick **Chalk**. Set the brush size to about 100.
3. In the brush settings find the row that says **Flat Face**. Tap the **small triangle** on its left, and set **Direction** to **Pen Direction**.
4. Draw a few lines the same way, some with the pen leaning to the right and some with it leaning towards you. The lines should change between wide and thin.
5. Turn **Pen tilt** off. The brush should stop turning with the pen.
6. **Please check this one:** take a scatter brush whose shape has a clear top and bottom, set **Angle Control** to **Pen Direction** and lean the pen to the right. If the shape is upside down, tell me: then the direction is half a turn off. A flat brush can't show that.

If nothing turns, check whether the tablet reports tilt at all: *Help > Report a problem > My pen doesn't draw right* opens a short pen check. Hold the pen on it: it shows a line such as "tilt 40°, leaning 90°" (0 = up, 90 = right).

## What was checked

- On a Galaxy Tab S6 Lite (2022) with SAI 2026.12.01: Chalk, set to Pen Direction, turns with the pen.
- All tests of the app and of the DLL pass.
- In Wine on a Mac, with the DLL of this build and a small program in SAI's place: every direction arrived as it was sent, and the freeze fix went into SAI's function.

## What is not done

- Whether the direction is half a turn off hasn't been checked (step 6 above).
- Other tablets and pens haven't been tried.
- The Japanese, Russian and Chinese texts of the switch haven't been read by a native speaker.
- The macOS app doesn't send the direction.
- Nothing is in main. The next release needs versionCode 117 or higher.
