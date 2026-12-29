# Architecture

MouseTraining is structured into five small, focused Python modules with minimal dependencies (`tkinter`, `threading`, `time`, `random`, and `Pillow`).

## Module Overview

| File | Primary Responsibility |
| --- | --- |
| [`main.py`](../main.py) | Entry point: instantiates `Game` and calls `game.lunsh()`. |
| [`app.py`](../app.py) | Owns the Tkinter root window and canvas, builds the wall layout, resolves collisions, computes action rewards, binds manual keys, and runs the autonomous loop. |
| [`mouse.py`](../mouse.py) | Manages the mouse sprite (`mouse.jpg`), position, orientation (`rotation`), movement, rotation, and temporary tactile probe offsets. |
| [`wall.py`](../wall.py) | Represents a single `50×50` px wall block, draws it on the canvas, and checks overlap against the mouse bounding box. |
| [`memory.py`](../memory.py) | Implements the sensorimotor interaction graph (`Node`, `Memory`), transition recording, and Dijkstra-inspired action selection. |

## Execution Flow

```mermaid
flowchart TD
    Main["main.py: Game().lunsh()"] --> Thread["Background Thread: Game.animation()"]
    Main --> TK["Main Thread: root.mainloop()"]
    TK -- "KeyPress (z/q/d, X11 arrows)" --> DoAction["Game.doAction(action)"]
    Thread -- "sleep(0.01s)" --> Choose["Memory.chooseBestAction()"]
    Choose --> DoAction
    DoAction --> MouseMove["Mouse action (forward/turn/touch)"]
    MouseMove --> Collision["Game.__verify_colision() -> Wall.isCollision()"]
    Collision -- "Revert if collision or touch action" --> Redraw["Canvas delete & Mouse.draw()"]
    Redraw --> Reward["Game.performance(action, collision)"]
    Reward --> Update["Memory.update(Node(action, result))"]
    Update --> Log["Accumulate score & log to stdout"]
    Log --> Thread
```

## Coordinate System & Arena Layout

MouseTraining uses Tkinter's canvas coordinate system:

- Origin `(0, 0)` is the **top-left** corner of the `600×400` px canvas.
- `x` increases to the **right** (`0..600`); `y` increases **downward** (`0..400`).

### Grid & Walls (`Game.create_wall`)

The canvas is tiled on a `50×50` pixel grid (`12` columns × `8` rows = `96` cells):

1. **Perimeter walls:** Top row (`y = 0`), bottom row (`y = 350`), left column (`x = 0`), and right column (`x = 550`). Note that the 4 corner coordinates `(0, 0)`, `(0, 350)`, `(550, 0)`, and `(550, 350)` are appended twice to `wall_list`.
2. **Interior obstacle block:** Cells spanning `x ∈ {100, 150, ..., 450}` and `y ∈ {100, 150, 200, 250}`, **excluding** `(450, 100)` (`x = width - 100 - 50`, `y = 100`), which creates a 1-tile recess in the upper-right interior.

This produces `71` `Wall` instances in `self.wall_list` covering `67` unique blocked tiles and `29` navigable corridor tiles:

```text
x:   0   50  100 150 200 250 300 350 400 450 500 550
y=0  #   #   #   #   #   #   #   #   #   #   #   #
50   #   M   .   .   .   .   .   .   .   .   .   #
100  #   .   #   #   #   #   #   #   #   .   .   #
150  #   .   #   #   #   #   #   #   #   #   .   #
200  #   .   #   #   #   #   #   #   #   #   .   #
250  #   .   #   #   #   #   #   #   #   #   .   #
300  #   .   .   .   .   .   .   .   .   .   .   #
350  #   #   #   #   #   #   #   #   #   #   #   #
```

## Mouse Geometry, Rotation, and Movement

- **Sprite size:** `mouse.jpg` is resized to `48×48` px (`Mouse.__init__`).
- **Initial state:** `(coordX, coordY) = (51, 51)`, `rotation = 0`, `speed = 25` px.
  - Because the mouse is placed at `(51, 51)` inside the `(50, 50)..(100, 100)` corridor cell and its collision check covers `[x, x + 48] × [y, y + 48]`, it starts with a 1-pixel clearance from adjacent wall edges (`x = 50`, `y = 50`, `x = 100`, `y = 100`).
- **Step granularity:** Each `forward()` or `touch*()` step shifts coordinates by `25` px (half a tile width).
- **Rotation convention:** PIL's `Image.rotate(angle)` rotates counter-clockwise:

| `rotation` (degrees) | Heading | `forward()` delta | `touchLeft()` delta | `touchRight()` delta |
| --- | --- | --- | --- | --- |
| `0` | North (up) | `coordY -= 25` | `coordX -= 25` | `coordX += 25` |
| `90` or `-270` | West (left) | `coordX -= 25` | `coordY -= 25` | `coordY += 25` |
| `180` or `-180` | South (down) | `coordY += 25` | `coordX += 25` | `coordX -= 25` |
| `270` or `-90` | East (right) | `coordX += 25` | `coordY += 25` | `coordY -= 25` |

## Collision Detection & Tactile Probes

1. Before applying an action, `Game.doAction` saves `oldCoord = (self.mouse.coordX, self.mouse.coordY)`.
2. The selected `Mouse` method updates coordinates (for movement and touch probes) or rotation (for turns).
3. `Game.__verify_colision()` checks `wall.isCollision(mouseX, mouseY)` for every `Wall` in `self.wall_list`.
   - `Wall.isCollision` tests whether any integer pixel `(x, y)` in `[mouseX, mouseX + 48] × [mouseY, mouseY + 48]` falls inside `[wallX, wallX + 50] × [wallY, wallY + 50]`.
4. If `collision` is `True` **or** `numAction > 2` (any of the three touch actions), the mouse's coordinates are restored to `oldCoord`. Touch actions therefore probe the space 25 px away without moving the mouse.
5. The previous canvas image item is deleted and redrawn via `self.mouse.draw(self.canevas)`.

## Architectural Notes & Known Limitations

- **Tkinter thread safety:** `Game.animation()` runs in a worker `threading.Thread` and directly invokes `Canvas.delete` and `Canvas.create_image`. Tkinter is designed to be updated from the main thread (typically via `root.after()`), so cross-thread canvas access can be fragile on some platforms.
- **Shutdown lifecycle:** The animation thread is non-daemon and loops with `while True`, so closing the GUI window does not cleanly signal the thread to exit.
- **East/West tactile probe axes:** When facing West (`90` / `-270`), `touchLeft` probes north (`coordY -= 25`) and `touchRight` probes south (`coordY += 25`); when facing East (`270` / `-90`), `touchLeft` probes south (`coordY += 25`) and `touchRight` probes north (`coordY -= 25`). Relative to the mouse's own left/right sides, these two orientations are inverted compared to the North/South cases.
- **Collision complexity:** `Wall.isCollision` iterates over up to `49 × 49 = 2,401` pixel coordinates per wall (`71` walls per step) rather than using a constant-time rectangle intersection test.
- **Working-directory dependency:** `Mouse.__init__` opens `./mouse.jpg` relative to the process's current working directory.
