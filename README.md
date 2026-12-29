# MouseTraining

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Python](https://img.shields.io/badge/Python-3.x-blue.svg)

**MouseTraining** is a lightweight 2D Python/Tkinter simulation in which an autonomous virtual mouse learns to navigate a walled maze through sensorimotor interactions, a reward-based performance signal, and an online graph memory powered by a Dijkstra-inspired action-selection algorithm.

## Features

- **Interactive 2D Maze Simulation:** Built with Python's `tkinter` canvas (`600×400` px) and Pillow (`PIL`) for rendering a rotating mouse sprite (`mouse.jpg`) inside a `50×50` px tile arena.
- **Sensorimotor Action Space:** Supports movement (`forward`, `turnLeft`, `turnRight`) as well as non-displacing tactile probes (`touchFront`, `touchLeft`, `touchRight`) to sense surrounding walls.
- **Online Graph Memory:** Dynamically records experienced `(action, reward)` interactions as nodes and transitions in a directed graph (`memory.py`).
- **Exploration & Exploitation:** Explores randomly until the current interaction node has observed enough transitions, then selects actions using a maximum-cumulative-reward variant of Dijkstra's algorithm.
- **Manual Keyboard Override:** Allows manual movement and rotation via keyboard shortcuts alongside the autonomous simulation loop.

## Arena Overview

The arena is a `12×8` grid of `50×50` pixel cells (`600×400` px) forming a perimeter corridor around a central obstacle block with a single-cell cutout in the upper-right interior:

```text
############
#M.........#
#.#######..#
#.########.#
#.########.#
#.########.#
#..........#
############
```

- `#` — Wall block (`50×50` px, rendered in `#0F0`)
- `.` — Open corridor tile
- `M` — Initial mouse position at `(51, 51)` facing north (`rotation = 0°`)

## Quick Start

### Prerequisites

- **Python 3** (with `tkinter` enabled)
- **Pillow** (`PIL` and `ImageTk`)

> **Linux note:** If `tkinter` or `ImageTk` is not bundled with your Python installation, install the OS packages (for example, on Debian/Ubuntu: `sudo apt-get install python3-tk python3-pil.imagetk`).

### Installation

```bash
git clone https://github.com/Ayoub-BOUCHACHIA/MouseTraining.git
cd MouseTraining
pip install pillow
```

### Running the Simulation

Run `main.py` from the repository root so `./mouse.jpg` is resolved correctly:

```bash
python3 main.py
```

The Tkinter window will open and the autonomous loop will begin executing actions every `0.01` seconds while printing memory size, chosen action, immediate reward, and cumulative score to the terminal:

```text
memory size 4
forward 200 180
```

### Manual Controls

While the window is focused, you can manually trigger movement actions:

| Key | Action | Action ID |
| --- | --- | --- |
| `z` or Up Arrow (`keycode 111` on Linux/X11) | Move forward | `0` |
| `q` or Left Arrow (`keycode 113` on Linux/X11) | Turn left (`+90°`) | `1` |
| `d` or Right Arrow (`keycode 114` on Linux/X11) | Turn right (`-90°`) | `2` |

## Project Structure

```text
MouseTraining/
├── main.py              # Entry point — instantiates Game and launches the simulation
├── app.py               # Game window, maze generation, collision check, rewards, and main loop
├── mouse.py             # Mouse sprite rendering, movement, rotation, and tactile probes
├── wall.py              # Wall tile rendering and bounding-box collision check
├── memory.py            # Interaction graph (Node, Memory) and Dijkstra-inspired action selector
├── mouse.jpg            # Mouse sprite asset
├── docs/                # Detailed project documentation
│   ├── README.md
│   ├── getting-started.md
│   ├── architecture.md
│   ├── learning-algorithm.md
│   └── api-reference.md
├── CONTRIBUTING.md      # Contribution guidelines and development workflow
├── CONTRIBUTORS.md      # Project authors and contributors
└── LICENSE              # MIT License
```

## Documentation

Full documentation lives in the [`docs/`](docs/README.md) directory:

- [Getting Started](docs/getting-started.md) — Environment setup, running the simulation, controls, and troubleshooting.
- [Architecture](docs/architecture.md) — Module responsibilities, coordinate system, maze geometry, and execution lifecycle.
- [Learning Algorithm](docs/learning-algorithm.md) — Action space, reward function, interaction graph, Dijkstra-inspired planning, and known limitations.
- [API Reference](docs/api-reference.md) — Reference for all classes, attributes, and methods across the codebase.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for setup instructions, coding conventions, suggested improvements, and how to open a pull request.

See [CONTRIBUTORS.md](CONTRIBUTORS.md) for the list of people who have contributed to this project.

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.
