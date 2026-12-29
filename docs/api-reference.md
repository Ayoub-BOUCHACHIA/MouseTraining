# API Reference

This document describes the modules, classes, attributes, and methods implemented in **MouseTraining**, using the exact identifiers present in the codebase.

---

## `main.py`

Application entry point. Creates a `Game` instance and invokes `game.lunsh()`.

---

## `app.py`

### `class Game`

Coordinates the Tkinter window, arena walls, mouse agent, collision checks, reward calculation, keyboard handling, and autonomous simulation loop.

#### Attributes

| Attribute | Type | Default / Initial Value | Description |
| --- | --- | --- | --- |
| `wall_list` | `list[Wall]` | `[]` (populated with `71` walls) | All wall blocks drawn in the arena. |
| `root` | `tkinter.Tk` | `Tk()` | Root Tkinter application window. |
| `width` | `int` | `600` | Canvas width in pixels. |
| `height` | `int` | `400` | Canvas height in pixels. |
| `speed` | `float` | `0.01` | Delay in seconds between autonomous steps in `animation()`. |
| `score` | `int` | `0` | Cumulative reward earned during `animation()`. |
| `canevas` | `tkinter.Canvas` | `Canvas(..., background='#FFF')` | White drawing surface for walls and the mouse sprite. |
| `mouse` | `Mouse` | `Mouse()` | The simulated mouse instance. |
| `canevasMouse` | `int` | Canvas item ID | Current Tkinter canvas image handle for the mouse sprite. |
| `memory` | `Memory` | `Memory()` | Graph memory and action selector. |
| `result` | `int` | `0` | Initialized result field (`0`). |

#### Methods

- **`__init__(self)`**
  Initializes the window, canvas, walls (`create_wall()`), mouse, `<KeyPress>` binding, and `Memory`.
- **`lunsh(self)`**
  Starts `self.animation` on a new `threading.Thread` and enters `self.root.mainloop()`.
- **`create_wall(self)`**
  Populates `self.wall_list` and draws the perimeter walls and interior block (`50×50` px tiles, with an open cutout at `(450, 100)`).
- **`__verify_colision(self) -> bool`** *(private)*
  Returns `True` if any `Wall` in `self.wall_list` reports a collision with `(self.mouse.coordX, self.mouse.coordY)`; otherwise `False`.
- **`doAction(self, numAction: int) -> int`**
  Executes action `numAction` (`0..5`) on `self.mouse`, checks collisions, reverts mouse coordinates if a collision occurred or `numAction > 2`, redraws the mouse on `self.canevas`, and returns `self.performance(numAction, collision)`.
- **`performance(self, numAction: int, collision: bool) -> int`**
  Computes the numeric reward for an action outcome:
  - `0` (`forward`): `-200` on collision, `+200` otherwise.
  - `1` (`turnLeft`), `2` (`turnRight`): `-20`.
  - `3..5` (`touchFront`, `touchLeft`, `touchRight`): `-20` on collision, `-10` otherwise.
- **`__onKeyPress(self, e)`** *(private)*
  Tkinter `<KeyPress>` callback mapping `z`/keycode `111` to `doAction(0)`, `q`/keycode `113` to `doAction(1)`, and `d`/keycode `114` to `doAction(2)`.
- **`animation(self)`**
  Infinite autonomous loop: sleeps `self.speed` seconds, queries `self.memory.chooseBestAction()`, executes `self.doAction(action)`, records `Node(action, result)` via `self.memory.update(...)`, accumulates `self.score`, and prints memory size, action name, reward, and score.

---

## `mouse.py`

### `class Mouse`

Represents the mouse's sprite, coordinates, heading, movement, and tactile probes.

#### Attributes

| Attribute | Type | Default / Initial Value | Description |
| --- | --- | --- | --- |
| `image` | `PIL.Image.Image` | `./mouse.jpg` resized to `(48, 48)` | Base mouse sprite image. |
| `tkImage` | `PIL.ImageTk.PhotoImage` | Set in `draw()` | Rotated Tkinter photo image retained to prevent garbage collection. |
| `speed` | `int` | `25` | Translation distance in pixels per step or probe. |
| `coordX` | `int` | `51` | Top-left `x` coordinate of the mouse sprite. |
| `coordY` | `int` | `51` | Top-left `y` coordinate of the mouse sprite. |
| `rotation` | `int` | `0` | Current rotation angle in degrees (`0`, `±90`, `±180`, `±270`). |

#### Methods

- **`__init__(self)`**
  Loads `./mouse.jpg`, resizes it to `48×48` px, and sets default speed, position `(51, 51)`, and rotation `0`.
- **`draw(self, canevas) -> int`**
  Rotates `self.image` by `self.rotation`, wraps it in `ImageTk.PhotoImage`, places it on `canevas` at `(self.coordX, self.coordY)` with `anchor="nw"`, and returns the canvas item ID.
- **`turnLeft(self)`**
  Rotates counter-clockwise by `90°` (wraps `270` to `0`).
- **`turnRight(self)`**
  Rotates clockwise by `90°` (wraps `-270` to `0`).
- **`forward(self)`**
  Advances `(coordX, coordY)` by `self.speed` (`25` px) in the current facing direction.
- **`touchFront(self)`**
  Delegates to `self.forward()` to temporarily position the mouse for front-wall collision sensing.
- **`touchLeft(self)`**
  Offsets `(coordX, coordY)` by `self.speed` (`25` px) along the perpendicular axis for left-side probing.
- **`touchRight(self)`**
  Offsets `(coordX, coordY)` by `self.speed` (`25` px) along the opposite perpendicular axis for right-side probing.

---

## `wall.py`

### `class Wall`

Represents a single `50×50` pixel rectangular obstacle.

#### Attributes

| Attribute | Type | Description |
| --- | --- | --- |
| `coordX` | `int` | Top-left `x` coordinate of the wall tile. |
| `coordY` | `int` | Top-left `y` coordinate of the wall tile. |

#### Methods

- **`__init__(self, x: int, y: int)`**
  Stores `(x, y)` as `(self.coordX, self.coordY)`.
- **`draw(self, canevas)`**
  Draws a `50×50` px green (`#0F0`) rectangle on `canevas` from `(coordX, coordY)` to `(coordX + 50, coordY + 50)`.
- **`isCollision(self, mouseX: int, mouseY: int) -> bool`**
  Returns `True` if any integer coordinate `(x, y)` in `range(mouseX, mouseX + 49) × range(mouseY, mouseY + 49)` lies within `[coordX, coordX + 50] × [coordY, coordY + 50]`; otherwise `False`.

---

## `memory.py`

### Module Constants

- **`actionNames: list[str]`**
  `["forward", "turnLeft", "turnRight", "touchFront", "touchLeft", "touchRight"]`

### `class Node`

Represents a unique `(action, value)` sensorimotor interaction and its observed successor transitions.

#### Attributes

| Attribute | Type | Description |
| --- | --- | --- |
| `name` | `str` | Unique key formatted as `actionNames[action] + str(value)` (e.g., `"forward200"`). |
| `action` | `int` | Action ID (`0..5`). |
| `value` | `int` | Reward received for the action. |
| `childs` | `list[Node]` | Outgoing directed edges to interaction nodes observed immediately after this node. |

#### Methods

- **`__init__(self, action: int, value: int)`**
  Initializes the interaction node and empty `childs` list.
- **`addChild(self, node: Node)`**
  Appends `node` to `self.childs`.
- **`isChild(self, node: Node) -> bool`**
  Returns `True` if a node with `node.name` is already in `self.childs`.

### `class Memory`

Stores the directed graph of interaction nodes and selects actions via random exploration or Dijkstra-inspired reward maximization.

#### Attributes

| Attribute | Type | Default / Initial Value | Description |
| --- | --- | --- | --- |
| `nodes` | `list[Node]` | `[]` | Known interaction nodes registered in memory. |
| `currentNode` | `Node \| None` | `None` | Most recently enacted interaction node. |
| `bestNode` | `Node \| None` | `None` | Node with the highest observed `value`. |
| `tabDistance` | `list[int]` | Created by `initDijkstra()` | Working distance/score array used during `dijkstra()`. |

#### Methods

- **`__init__(self)`**
  Initializes empty `nodes`, `currentNode = None`, and `bestNode = None`.
- **`size(self) -> int`**
  Returns total count of nodes plus outgoing child edges across `self.nodes`.
- **`getMemoryIndex(self, node: Node) -> int`**
  Returns the index of the node matching `node.name` in `self.nodes`, or `-1` if absent.
- **`initDijkstra(self, nodeDepart: Node)`**
  Initializes `self.tabDistance` to `-1000000` for all nodes and sets the starting node's entry to `0`.
- **`getNodeWithMinValue(self, nodes: list[Node]) -> Node`**
  Unused helper intended to return the lowest-value node *(note: passes a lambda without `key=` in Python 3)*.
- **`update(self, node: Node)`**
  Updates `bestNode`, inserts unseen nodes into `self.nodes`, links `self.currentNode -> node` if not already linked, and advances `self.currentNode`.
- **`chooseBestAction(self) -> int`**
  Returns a random integer in `0..5` while `currentNode` is `None` or has fewer than `9` children; otherwise returns `self.dijkstra(self.currentNode)`.
- **`searchBestNode(self, listNodesIndex: list[int]) -> int | None`**
  Returns the index in `listNodesIndex` with the highest `self.tabDistance` value.
- **`updateDistance(self, node1: Node, node2: Node)`**
  Relaxes edge `node1 -> node2`: updates `tabDistance[node2]` if `tabDistance[node1] + node2.value` is greater.
- **`dijkstra(self, nodeDepart: Node) -> int`**
  Runs the greedy max-value relaxation from `nodeDepart` over `self.nodes` and returns `self.nodes[self.getPath()].action`.
- **`getPath(self) -> int`**
  Finds all indices achieving the maximum value in `self.tabDistance` and returns one chosen uniformly at random.
