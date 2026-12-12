---
name: manualmode
description: >
  Controls the user's REAL mouse and keyboard on Windows through pyautogui,
  like a person operating the computer, for tasks that only work by actually
  clicking in a real window (desktop apps, a browser where the user is
  already logged in, calibrating an automation, checking something
  visually). Detects when the target window loses focus (the user clicked
  something else, or Windows refused to grant focus) and refocuses it before
  continuing, instead of stalling or clicking blindly in the wrong window.
  Use when the user says "manual mode", "manualmode", "use my PC",
  "control my screen", "do this in my X window", or explicitly asks you to
  operate their computer directly instead of only writing or running code.
---

# Manual mode: real mouse and keyboard control on the user's PC

This is NOT a sandboxed browser pane or a computer-use MCP. It is
`pyautogui` running from the Bash tool, moving the PHYSICAL mouse and
keyboard of the Windows session the user is logged into right now. Only
use it when the user asks for it explicitly (the skill name, or a clear
request to use their PC or screen). Never reach for it on your own as a
shortcut for work that does not need it (headless server automation,
scraping: use Playwright/CDP for that, it is more robust and does not take
over the user's screen).

## Required warning before you start

Before the first real click or keystroke, warn the user in one sentence:
*"I'm going to use your real mouse and keyboard now, please don't use the
PC until I'm done."* If the task is long (minutes), remind them if they
come back in the middle.

**Never** type a password, PIN, 2FA code or payment data, even if the user
asks. Stop and hand that step back to them to do by hand (credentials never
pass through you).

## Environment prerequisite (Windows)

`pyautogui` + `pyscreeze` have a known version bug on some installs:
`pyautogui==0.9.53` imports `grab` from `pyscreeze`, but `pyscreeze>=1.0` no
longer exports it, so every `pyautogui.screenshot()`/`click()` fails with
`PyAutoGUIException`. If that happens, fix it with:

```bash
python3 -m pip install "pyscreeze==0.1.28" --quiet
```

Confirm it works before going on:
```bash
python3 -c "import pyautogui; print(pyautogui.screenshot().size)"
```

You also need `pygetwindow` (find and focus windows by title): same
`pip install` if it is missing.

## The main loop: screenshot → act → verify

Never chain several clicks blindly hoping each one works. After ANY action
that changes the screen (click, typing, Enter, window switch), take a new
screenshot and look at it before the next step. Screenshots always go to a
file (there is no image stdout): save to a fixed path in your scratchpad
and use the `Read` tool to "see" it:

```bash
python3 -c "
import pyautogui
img = pyautogui.screenshot()
img.save(r'<SCRATCHPAD>\_manualmode_screenshot.png')
print(img.size)
"
```
Then `Read` that same path. Repeat at every relevant step. It is slower
than trusting blindly, but it is what prevents clicking in the wrong place
without noticing (real example: a badly calibrated click opened a new tab
and destroyed the progress of a half-filled form).

## Find and focus the right window

Use `pygetwindow` to find it by a title substring (do not assume the window
is already focused):

```python
import pygetwindow as gw
import time

def find_window(title_substr):
    for w in gw.getAllWindows():
        try:
            if title_substr.lower() in w.title.lower():
                return w
        except Exception:
            continue
    return None

def activate_and_verify(window, attempts=3):
    import ctypes
    for _ in range(attempts):
        try:
            window.activate()
        except Exception:
            pass
        time.sleep(1.0)
        try:
            if ctypes.windll.user32.GetForegroundWindow() == window._hWnd:
                return True
        except Exception:
            pass
    return False
```

`window.activate()` can fail silently if Windows refuses to give the
foreground to the calling process (common when the caller is a background
process with no recent input). That is why you check with
`GetForegroundWindow()` afterwards instead of trusting that `activate()`
"worked" because it raised no exception.

## Detect focus loss in the MIDDLE of the task

After any pause (waiting for an upload, for processing, or just between
slow steps), **before you click again**, confirm the right window is still
in front: the user may have clicked something else in the meantime (Claude
Code, another app, etc.):

```python
import ctypes

def refocus_if_needed(window):
    if ctypes.windll.user32.GetForegroundWindow() != window._hWnd:
        return activate_and_verify(window)
    return True
```

Call it before every sensitive action (not every single click, but after
any `sleep`/wait). If `refocus_if_needed` returns `False` after all
attempts, STOP and tell the user instead of clicking blindly in whatever
window is in front now: it may be Claude Code itself or something they are
actively using.

## Typing text with accents or special characters

`pyautogui.typewrite()` drops characters outside basic ASCII (and sometimes
`?` in URLs). For any text with accents, emoji or special punctuation,
paste through the clipboard instead of typing key by key:

```bash
python3 -c "
open(r'<SCRATCHPAD>\_manualmode_clip.txt', 'w', encoding='utf-8').write('''YOUR TEXT HERE''')
"
powershell -NoProfile -Command "Get-Content -LiteralPath '<SCRATCHPAD>\_manualmode_clip.txt' -Raw -Encoding UTF8 | Set-Clipboard"
python3 -c "
import pyautogui, time
pyautogui.hotkey('ctrl','v')
time.sleep(0.3)
"
```

## Native Windows dialogs (open file, save, etc.)

When a native dialog opens (a `Ctrl+O` equivalent, a "Choose file"
button), the "File name" field usually already has focus. Click it anyway
to be sure, type the **full absolute path** of the file, and press `Enter`.
Do not navigate folders by clicking icon after icon: that is far more
fragile than pasting the full path. To pick several files from one folder,
type the folder path, press `Enter`, then type the names in quotes
separated by spaces (`"a.zip" "b.zip"`).

## Zoom and resolution

Actions calibrated to fixed pixel coordinates (`pyautogui.click(x, y)`)
only hold for the zoom and resolution they were measured at. When you
calibrate a click on something you have not seen before: take the
screenshot, **read the image yourself** to estimate the element's
coordinates (do not guess), and confirm with a click + verification
screenshot before moving on. Prefer resetting the browser zoom to 100%
(`Ctrl+0`) before calibrating, so the same coordinates can be reused later.

## Clean up at the end

If the task left something half-done (an open tab, a hanging dialog, an
unsaved draft) and you will not continue, close or discard it before you
finish: do not leave the user's browser in an odd state. Delete the
temporary screenshot and clipboard files from the scratchpad when you are
done.

## When NOT to use this

- Automation that will run on its own, unattended, in production (e.g. a
  bot posting to social media every day): prefer headless Playwright/CDP
  (no dependency on window focus or an unlocked screen, and it does not
  take over the user's mouse). `manualmode` is for LIVE interactive
  sessions with the user aware, not for recurring unattended automation.
- Anything that asks for a password, 2FA or payment data: stop and hand it
  back to the user.
- If the user has not confirmed they are nearby and aware: ask before
  taking over their mouse by surprise.
