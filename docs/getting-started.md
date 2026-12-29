# Getting Started

This guide explains how to install dependencies, launch **MouseTraining**, interact with the simulation, and resolve common setup issues.

## Prerequisites

- **Python 3** (tested with standard Python 3 installations)
- **Tkinter** (Python standard library GUI toolkit)
- **Pillow** (`PIL`, including `ImageTk` support for Tkinter)

## Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/Ayoub-BOUCHACHIA/MouseTraining.git
   cd MouseTraining
   ```

2. **(Optional) Create and activate a virtual environment:**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

   On Windows (PowerShell):

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

3. **Install Pillow:**

   ```bash
   pip install pillow
   ```

4. **Platform-specific Tkinter notes:**
   - **Debian / Ubuntu:** Tkinter and `ImageTk` are packaged separately from core Python:
     ```bash
     sudo apt-get update && sudo apt-get install python3-tk python3-pil.imagetk
     ```
   - **Fedora:**
     ```bash
     sudo dnf install python3-tkinter
     ```
   - **macOS / Windows:** Official installers from [python.org](https://www.python.org/downloads/) bundle Tkinter by default. If using Homebrew Python on macOS, install `python-tk`.

5. **Verify your environment:**

   ```bash
   python3 -c "import tkinter; from PIL import Image, ImageTk; print('Environment OK')"
   ```

## Running the Simulation

Launch the application **from the repository root directory**:

```bash
python3 main.py
```

> **Important:** `mouse.py` loads the sprite via a relative path (`./mouse.jpg`). Running `python3 main.py` from another working directory will raise a `FileNotFoundError`.

Once started:

- A `600×400` pixel Tkinter window appears showing green (`#0F0`) wall blocks on a white (`#FFF`) background and the mouse starting near the top-left corner at `(51, 51)`.
- A background thread runs `Game.animation()`, choosing and executing one action every `0.01` seconds (`Game.speed`).
- Each step logs the memory graph size, action name, immediate reward, and cumulative score to standard output:

  ```text
  memory size 12
  forward 200 340
  memory size 13
  touchFront -10 330
  ```

## Manual Controls

You can inject manual actions while the Tkinter window is focused (`Game.__onKeyPress` in `app.py`):

| Input | Mapped Action | Action ID | Effect |
| --- | --- | --- | --- |
| `z` or X11 Up Arrow (`keycode == 111`) | `forward` | `0` | Moves 25 px in the current heading if clear |
| `q` or X11 Left Arrow (`keycode == 113`) | `turnLeft` | `1` | Rotates counter-clockwise by `90°` |
| `d` or X11 Right Arrow (`keycode == 114`) | `turnRight` | `2` | Rotates clockwise by `90°` |

> **Notes on manual input:**
> - `z`, `q`, `d` match an AZERTY directional layout; arrow keycodes `111`, `113`, and `114` are specific to Linux/X11. On macOS and Windows, use `z`, `q`, and `d`.
> - Manual actions directly invoke `doAction()` without pausing the autonomous `animation()` loop and without updating `Memory` or `Game.score`.

## Adjusting Simulation Speed

Simulation step cadence is controlled by `self.speed` in `Game.__init__` (`app.py`), defaulting to `0.01` seconds between actions. Increase this value (for example, to `0.1` or `0.25`) to observe individual turns and tactile probes more easily.

## Troubleshooting

### `FileNotFoundError: [Errno 2] No such file or directory: './mouse.jpg'`

Make sure your current working directory is the repository root (`MouseTraining/`) where `mouse.jpg` is located before executing `python3 main.py`.

### `ModuleNotFoundError: No module named 'tkinter'` or `ImportError: cannot import name 'ImageTk'`

Install your operating system's Tk bindings for Python (such as `python3-tk` and `python3-pil.imagetk` on Debian/Ubuntu) and ensure Pillow is installed in the active Python environment.

### `TclError` When Closing the Window

`Game.animation()` runs in an infinite non-daemon thread (`while True`). Closing the Tkinter window destroys the canvas while the thread continues running, which can print a `TclError` in the terminal. Stop the process with `Ctrl+C` if the terminal does not exit immediately.
