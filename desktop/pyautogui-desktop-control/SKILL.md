---
name: pyautogui-desktop-control
description: Use when controlling the desktop via PyAutoGUI.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags:
      - desktop
      - automation
      - gui
    related_skills: []
---

## When to Use
Use when controlling the desktop, moving the mouse, clicking, typing, or taking screenshots with PyAutoGUI on Xwayland/X11.

# PyAutoGUI Desktop Control

## Environment Setup
PyAutoGUI requires the X11 display environment variable on Hyprland/Xwayland:
```python
import os
os.environ['DISPLAY'] = ':0'
import pyautogui

# Safety settings
pyautogui.FAILSAFE = True  # Move mouse to any corner to abort
pyautogui.PAUSE = 0.5      # Pause after each action
```

## Core Functions
- **Screen Size:** `width, height = pyautogui.size()`
- **Mouse Position:** `x, y = pyautogui.position()`
- **Move & Click:** 
  - `pyautogui.moveTo(x, y, duration=0.2)`
  - `pyautogui.click(x, y)`
  - `pyautogui.rightClick(x, y)`
  - `pyautogui.doubleClick(x, y)`
- **Keyboard:**
  - `pyautogui.write('Hello world!', interval=0.05)`
  - `pyautogui.press('enter')`
  - `pyautogui.hotkey('ctrl', 'c')`
- **Screenshot:**
  - `screenshot = pyautogui.screenshot()`
  - `screenshot.save('/tmp/screenshot.png')`
