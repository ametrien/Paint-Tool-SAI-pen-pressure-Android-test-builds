# 0.7.3-pretest18: what is different from 0.7.3-pretest15

Test build, published on the test-builds repo:
https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.3-pretest18

- versionCode 119, versionName `0.7.3-pretest18`. It is signed with the same key as 0.7.2 and the earlier test builds, so it installs over them without uninstalling. There's no way back to an older version without uninstalling.
- The source of this build is attached to it, with the source of `wintab32.dll` in `wintab-src/` (the same DLL as in 0.7.3-pretest15). It is not in main.
- Everything from [0.7.3-pretest15](PRETEST-0.7.3-15.md) is still in it: pen tilt, and the likely freeze fix too. The numbers in between (pretest16 and pretest17) were never published.

## The changes

### 1. SAI's size, set from Pen

SAI's buttons and text are small on most tablets at SAI's own 100%. Pen's start screen now has **SAI2's UI size**, under *Start SAI2*, below the landscape/portrait switch.

| | Size when SAI starts |
|---|---|
| New install | 150% |
| You already have Pen | The same as before, until you pick a size |

- The list has every size your SAI has: 100% to 200% in the Preview, up to 400% in the newer Alphas. *Fits this screen* is worked out from the size of your screen and its sharpness.
- A change shows the next time SAI starts.
- **It only works when SAI is on Auto** (*Window > Scaling of User Interface*). A new SAI is. A size picked in SAI itself wins, until Auto is picked there again. The (i) on the row says so too.

How it works: on Auto, SAI asks Windows for the screen's dpi each time it starts. Here Wine answers, and Pen writes that number (`LogPixels`) before SAI starts. SAI's own files and settings aren't changed.

`winhandler.exe`, Pen's helper beside SAI, now asks for true pixels. Without that, Wine would give it wrong positions once SAI isn't at 100%.

Code: `SaiSize.java`, `SaiPenSetup.java`, `SaiLauncherActivity.java`, `winhandler/winhandler.c`. Tests: `SaiSizeTest`.

### 2. Canvas size in Drawings

The page of a drawing now shows its **canvas size** in pixels, for .sai2, .psd, .psb, .png, .jpg, .bmp and .tga. Not for .sai files of SAI Ver.1: those are scrambled. *Size* on that page is now called *File size*.

Code: `CanvasSize.java`. Tests: `CanvasSizeTest`.

### 3. Two buttons have new names

*Start SAI* is now **Start SAI2**, and *Change SAI…* is now **Change SAI2…**. They do the same as before.

## How to try it

1. Close SAI (File > Exit) and install over Pen.
2. Start SAI and set *Window > Scaling of User Interface* to **Auto**. Close SAI.
3. On Pen's start screen, tap **SAI2's UI size** and pick another size. Start SAI: it should have that size.
4. **Please check this one:** does the pen still hit exactly where you point, in the corners of the screen too?
5. In *Drawings*, tap a drawing and look at *Canvas size*. Is it right?

## What was checked

- On a Galaxy Tab S6 Lite (2022) with SAI 2026.12.01 on Auto: SAI followed 300% and 150%.
- In Wine on a Mac, a new SAI (Alpha 2026.12.21, no licence, no settings) is on Auto and follows Pen's size from its first start.
- The canvas size: 6 real .sai2 files, and 42 .psd, .png, .jpg and .bmp files against what macOS says.
- All tests of the app pass.

## What is not done

- A completely new install hasn't been tried on a tablet, only in Wine on a Mac.
- Whether the pen hits the right spot at every size hasn't been checked closely (step 4 above).
- The Japanese, Russian and Chinese texts of the new setting haven't been read by a native speaker.
- Nothing is in main. The next release needs versionCode 120 or higher.
