# Learning Algorithm

MouseTraining implements an online, experience-driven decision loop in [`memory.py`](../memory.py) paired with the reward signal in [`app.py`](../app.py). Rather than tracking explicit `(x, y)` coordinates or maintaining a map of the maze, the mouse represents its world purely as a directed graph of experienced `(action, reward)` interactions.

## Action Space & Reward Function

The agent can execute six discrete actions defined by `actionNames` in `memory.py`:

| Action ID | Name | Category | Reward (No Collision) | Reward (Collision) | Moves Mouse? |
| --- | --- | --- | --- | --- | --- |
| `0` | `forward` | Movement | `+200` | `-200` | Yes (when clear) |
| `1` | `turnLeft` | Rotation | `-20` | `-20` | No (rotates `+90°`) |
| `2` | `turnRight` | Rotation | `-20` | `-20` | No (rotates `-90°`) |
| `3` | `touchFront` | Tactile probe | `-10` | `-20` | No |
| `4` | `touchLeft` | Tactile probe | `-10` | `-20` | No |
| `5` | `touchRight` | Tactile probe | `-10` | `-20` | No |

Key properties of `Game.performance(numAction, collision)`:

- Moving forward without colliding is the **only** positively rewarded outcome (`+200`).
- Bumping into a wall while moving forward incurs the heaviest penalty (`-200`).
- Turning always costs `-20`, regardless of collision state.
- Probing with `touchFront`, `touchLeft`, or `touchRight` costs `-10` when the probed side is free and `-20` when a wall is felt—providing lower-cost sensory feedback than bumping forward.

## Interaction Graph (`Node` & `Memory`)

Each step produces a `Node(action, value)` uniquely identified by the string concatenation `actionNames[action] + str(value)`. Across the six actions and their possible rewards, there are **10 possible distinct interaction nodes**:

- `forward200`, `forward-200`
- `turnLeft-20`, `turnRight-20`
- `touchFront-10`, `touchFront-20`
- `touchLeft-10`, `touchLeft-20`
- `touchRight-10`, `touchRight-20`

### Updating Memory (`Memory.update`)

On each autonomous tick after `result = self.doAction(action)`:

1. `Memory.bestNode` is updated if the new node's `value` exceeds the highest value seen so far.
2. If `currentNode` is `None` (the very first step), `currentNode` is set directly to the new node.
3. On every subsequent step:
   - `Memory` looks up `node.name` in `self.nodes` (`getMemoryIndex`). If unseen, the node is appended to `self.nodes`; otherwise the existing node instance is reused.
   - If the target node is not already in `self.currentNode.childs`, a directed edge `currentNode -> node` is added.
   - `self.currentNode` advances to the enacted node.

`Memory.size()` reports the total number of stored nodes plus the total number of directed edges (`len(nodes) + sum(len(n.childs) for n in nodes)`).

## Action Selection: Exploration vs. Exploitation

At each step, `Memory.chooseBestAction()` selects the next action ID:

```python
if self.currentNode is None or len(self.currentNode.childs) < 9:
    return randint(0, 5)
else:
    return self.dijkstra(self.currentNode)
```

- **Exploration phase:** While `currentNode` is `None` or has fewer than `9` recorded outgoing child transitions, the agent picks uniformly at random from actions `0..5`.
- **Exploitation phase:** Once `currentNode` has observed at least `9` distinct successor interactions (out of the 10 possible nodes), the agent delegates action choice to `self.dijkstra(self.currentNode)`.

## Dijkstra-Inspired Planning (`Memory.dijkstra`)

Unlike classical shortest-path Dijkstra (which minimizes positive edge weights), `Memory.dijkstra(nodeDepart)` maximizes cumulative node values:

1. **Initialization (`initDijkstra`):** Allocates `self.tabDistance = [-1000000] * len(self.nodes)` and sets `self.tabDistance[startIndex] = 0`.
2. **Greedy expansion loop:** Maintains a list of unvisited node indices (`0..len(self.nodes)-1`). On each iteration:
   - `searchBestNode(nodes)` picks the unvisited index `index1` with the highest current `tabDistance`.
   - Removes `index1` from the unvisited set.
   - For every child `s2` of `s1 = self.nodes[index1]`, calls `updateDistance(s1, s2)` to relax the distance:
     `tabDistance[s2] = max(tabDistance[s2], tabDistance[s1] + s2.value)`
3. **Action readout (`getPath`):** Finds all node indices achieving the maximum value in `self.tabDistance`, selects one uniformly at random when tied, and returns `self.nodes[chosenIndex].action`.

## Implementation Notes & Known Limitations

When studying or extending `memory.py`, keep these concrete behaviors of the current code in mind:

- **Direct destination action instead of first-hop backtracking:** `dijkstra()` returns the `action` of the node with the highest `tabDistance` rather than tracing predecessor pointers back to the first transition leaving `nodeDepart`.
- **Cycles and signed weights:** The interaction graph is cyclic and contains both positive (`+200`) and negative (`-10`, `-20`, `-200`) values. Standard single-visit Dijkstra relaxation does not guarantee exact longest paths on graphs with cycles and negative weights; here it functions as a greedy single-pass heuristic.
- **First interaction registration:** On the very first call to `update(node)`, `self.currentNode` is set without appending `node` to `self.nodes`. It enters `self.nodes` only once that interaction type occurs again on a later step (which naturally happens long before `len(childs) >= 9`).
- **Exploration threshold (`< 9`):** Because a node needs 9 distinct outgoing transitions to trigger `dijkstra()`, the agent spends its initial phase broadly exploring before switching to graph-based selection for well-explored states.
- **Unused helper method:** `Memory.getNodeWithMinValue(nodes)` is unused and passes a lambda as a positional argument to `sorted(nodes, lambda x: x.value)` instead of `key=lambda x: x.value`.
