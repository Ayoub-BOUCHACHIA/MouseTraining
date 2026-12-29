# Contributing to MouseTraining

Thank you for your interest in contributing to **MouseTraining**! Whether you are fixing a bug, refining the learning algorithm, improving cross-platform support, or expanding the documentation, your help is welcome.

## Ways to Contribute

- **Report bugs:** Open an issue describing the unexpected behavior, your operating system, Python version, and steps to reproduce.
- **Suggest enhancements:** Share ideas for new maze layouts, visualization controls, or learning strategies.
- **Submit code improvements:** Fix known issues, refactor modules, add tests, or improve performance.
- **Improve documentation:** Clarify explanations, add diagrams, or fix typos in `README.md` and `docs/`.

## Development Setup

1. **Fork** the repository on GitHub and **clone** your fork locally:

   ```bash
   git clone https://github.com/<your-username>/MouseTraining.git
   cd MouseTraining
   ```

2. **Add the upstream remote** to keep your fork synchronized:

   ```bash
   git remote add upstream https://github.com/Ayoub-BOUCHACHIA/MouseTraining.git
   ```

3. **Create a virtual environment** and install dependencies:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   pip install pillow
   ```

   Ensure Tkinter is available in your Python installation (`python3 -c "import tkinter, PIL"`). On Debian/Ubuntu systems, you may need `sudo apt-get install python3-tk python3-pil.imagetk`.

4. **Run the simulation** from the repository root to verify your setup:

   ```bash
   python3 main.py
   ```

## Pull Request Workflow

1. Create a descriptive branch from `master`:

   ```bash
   git checkout -b fix/short-description
   # or
   git checkout -b feat/short-description
   ```

2. Make focused, atomic changes. Keep unrelated refactors in separate pull requests.
3. Update documentation in `README.md` and `docs/` whenever behavior, controls, or public methods change.
4. Test your changes locally by running `python3 main.py` and exercising both autonomous and manual keyboard behavior.
5. Write clear commit messages describing **what** changed and **why**.
6. Push your branch to your fork and open a Pull Request against `master`, including:
   - A concise summary of the change.
   - The motivation or linked issue.
   - How you verified the change.

## Code & Documentation Guidelines

- **Python style:** Follow [PEP 8](https://peps.python.org/pep-0008/) for new code and additions. Preserve existing public method names unless a rename is an explicit, well-documented goal of the PR.
- **Minimal dependencies:** Keep external dependencies minimal (currently only `Pillow` alongside the Python standard library).
- **Documentation accuracy:** Keep [`docs/api-reference.md`](docs/api-reference.md), [`docs/architecture.md`](docs/architecture.md), and [`docs/learning-algorithm.md`](docs/learning-algorithm.md) aligned with the actual code.

## Good First Areas to Help

If you are looking for impactful improvements, consider tackling one of the known items documented in [`docs/architecture.md`](docs/architecture.md) and [`docs/learning-algorithm.md`](docs/learning-algorithm.md):

- **Thread-safe Tkinter loop:** Replace the background `threading.Thread` canvas updates in `app.py` with `self.root.after(...)` and handle clean window shutdown.
- **Cross-platform key bindings:** Bind `<Up>`, `<Left>`, and `<Right>` keysyms in addition to `z`/`q`/`d` so arrow keys work on macOS and Windows as well as Linux/X11.
- **Collision performance:** Replace the pixel-by-pixel nested loops in `Wall.isCollision` with O(1) axis-aligned bounding-box (AABB) checks.
- **Tactile probe orientation:** Review `Mouse.touchLeft` and `Mouse.touchRight` for east/west orientations (`rotation == 90/-270` and `270/-90`).
- **Path reconstruction & graph memory:** Improve action selection in `Memory.dijkstra` / `Memory.getPath` to select the immediate next step along the highest-value path and fix the unused `getNodeWithMinValue` helper.
- **Asset path resolution:** Resolve `mouse.jpg` relative to `mouse.py` (`pathlib.Path(__file__).resolve().parent / "mouse.jpg"`) so the app can be launched from any working directory.
- **Automated tests:** Add unit tests for `Wall`, `Mouse`, and `Memory` logic.

## Community Standards

Please be respectful, constructive, and welcoming in all issues, reviews, and discussions. Critique ideas and code, never people.

## License

By contributing to MouseTraining, you agree that your contributions will be licensed under the repository's [MIT License](LICENSE).
