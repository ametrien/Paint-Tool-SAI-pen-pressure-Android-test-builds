# 0.7.2-pretest2: what is different from 0.7.2-pretest

Test build, published on the test-builds repo:
https://github.com/ametrien/Paint-Tool-SAI-pen-pressure-Android-test-builds/releases/tag/v0.7.2-pretest2

- versionCode 80, versionName `0.7.2-pretest2`. It is signed with the same key as 0.7.1 and 0.7.2-pretest, so it installs over either without uninstalling.
- Built from branch `pretest-0.7.2-2` (commit 4226798): 0.7.2-pretest (59c76d4) plus 4 commits. It is not in main.
- Everything from [0.7.2-pretest](PRETEST-0.7.2.md) is still in it: SAI is made active after it starts, and Report a problem shows the DLL's wake log.

## The changes

### 1. SAI's question is brought out from behind its window (#14, #18)

**What it does:**

- Every 2 seconds, Pen looks at SAI's windows.
- It acts only when both are true:
  - SAI's main window is waiting for an answer (Windows has disabled it because one of SAI's questions is open);
  - that question is behind the main window.
- Then Pen brings the question to the front and gives it the focus, once.
- *Bring SAI back to the whole screen* and *Exit SAI* also bring the question out. If it is off the screen, they move it onto it.

Pen only changes which window is in front and which has the focus. It types and clicks nothing in SAI.

Code: `winhandler/winhandler.c` (`look_at_sai`, `bring_out_question`), `wh_hidden_question` in `winhandler/protocol.h`. Commit fdb8c3a.

**Why:**

- **Seen on the author's tablet, 2026-12-11.**
  - SAI had been swiped away, so at its next start it asked "Aborted Works are detected. Do you open Recovery Work dialog?".
  - That question opened 16 s after SAI's main window, *behind* it, and never became the active window.
  - The cursor moved, but SAI ignored every tap: it was waiting for an answer nobody could see.
  - Bringing the question to the front (by hand, from outside SAI) made it visible. Answering it made SAI work again.
- **The red ✕ is no proof.**
  - SAI's red ✕ in the corner stayed red the whole time and turned grey only later, after another window took the focus.
  - So "the ✕ stayed red" does not rule out a hidden question, as it seemed to in #14.
- **When SAI asks something at start:** after it was killed (swiped away, an update, Android closing it in the background), or about its licence. A reinstall removes that state for a while, which may be why a reinstall helped in #14 for some time.

**How sure:** certain for the author's tablet that day. For #14 and #18 it is one of two likely causes, not proven. The other is the inactive SAI that 0.7.2-pretest addresses. The window log below tells them apart.

### 2. The window log in Report a problem (#14, #18)

**What:**

- winhandler writes a line to `C:\saipen_windows.txt` each time SAI's windows change. Each line says:
  - how many windows SAI has (its main window and the ones it owns);
  - whether SAI's window takes input or waits for an answer;
  - where the question is, in front or BEHIND SAI's window, with its title;
  - which window has the focus: SAI's window, the question, another SAI window, a window that isn't SAI's, or none.
- It also writes a line for each question it brought out.
- *More → Report a problem* shows the last 12 lines.
- No drawing names: the titles of SAI's main window and of views are never written, only the title of the question.

Example from the author's tablet:

```
2026-12-11 13:05:51 SAI: 2 windows; SAI's window waits for an answer; question "Aborted Works" BEHIND SAI's window; focus: none
```

Code: `wh_sai_state_of` in `protocol.h`, `SaiWindowLog.java`. Commit 98fbd02.

**Why:** a report from a tester then says which cause it was:

| The log says | Cause |
|---|---|
| a question BEHIND SAI's window | the hidden question |
| SAI takes input, but the focus is none or not SAI | the inactive SAI |

### 3. The Windows tab over SAI

**What:** hold four fingers to open the settings over SAI. The new sixth tab, **Windows**, has two buttons:

- **Gather SAI's windows:**
  - each of SAI's windows is made normal if it is maximized;
  - then it is made no bigger than the screen and moved onto it;
  - then *Bring SAI back*.
- **Bring SAI back to the whole screen:** the same as the gesture and the on-screen key.

Both close the settings first, so the result is in sight. In English, Japanese, Russian and Chinese.

Code: `WindowsTab.java` (new), `GesturesOverlay.java`, `GATHER_SAI` (106) in winhandler. Commit 69c4c79.

**Why:** on the author's tablet a floating view, once maximized, could be neither moved nor closed. Its title bar was off the screen. This tab is a way out for any SAI window nobody can reach.

### 4. What's new

Four lines, in English, Japanese, Russian and Chinese:

- if SAI ignores taps, try this version, or send the report (it now also shows SAI's windows);
- a hidden question is now brought to the front;
- the Windows tab;
- for lag until a switch, send a speed log (from 0.7.2-pretest).

Commit 4226798.

## Who should test

| Who | What to do | What to send |
|---|---|---|
| **#18** and anyone whose SAI ignores taps | Install over 0.7.1 or 0.7.2-pretest, don't uninstall. Start SAI several times, with the licence. | Whether SAI reacts. If it doesn't: the *Report a problem* text. |
| **#14** (Galaxy Tab S11, One UI 9) | The same. | The same. |
| **Anyone** | Swipe SAI away once, then start it again: SAI asks "Aborted Works". | Whether the question is in front at once. |

**Who doesn't need it:** if 0.7.1 works for you, wait for the next release.

## What is not done

- Not yet seen working on a real tablet. The author's tablet has the same fix in a separate local build, and its next "Aborted Works" will show whether the question comes to the front.
- Nothing is in main. If testers confirm, these commits go into the next release, which needs versionCode 81 or higher.
