# A* Search

Finds the cheapest path from a start to a goal, using an estimate to search in the right direction first.

> **f(n) = g(n) + h(n)**
>
> - **g**: actual cost from the start to `n`
> - **h**: heuristic, the estimated cost from `n` to the goal

- `h = 0` gives Dijkstra: still optimal, but explores more.
- The path is optimal if `h` never overestimates (**admissible**). With a closed set, as below, `h` must also be **consistent**: it drops by at most the step cost on each step.
- On a grid with 4 moves, use the Manhattan distance. For road maps, use the straight-line distance.

## Algorithm

1. Put the start in the **open** list.
2. Take the open node with the lowest `f`. If it is the goal, stop.
3. Otherwise close it, and add its valid neighbors to the open list with their `g`, `h` and parent.
4. Repeat. If the open list runs out, there is no path.
5. Follow the parents back from the goal to rebuild the path.

## Implementation

```cpp
#include <algorithm>
#include <cstdlib>
#include <iostream>
#include <queue>
#include <vector>

struct Point { int x, y; };
struct Node {
    int x, y, g, f;
    bool operator>(const Node& other) const { return f > other.f; }
};

using Grid = std::vector<std::vector<int>>;  // 0 = free, 1 = obstacle

std::vector<Point> a_star(const Grid& grid, Point start, Point goal) {
    const int rows = grid.size(), cols = grid[0].size();
    auto h = [&](int x, int y) { return std::abs(x - goal.x) + std::abs(y - goal.y); };

    // min-heap: the lowest f comes out first
    std::priority_queue<Node, std::vector<Node>, std::greater<Node>> open;
    std::vector<std::vector<bool>> closed(rows, std::vector<bool>(cols, false));
    std::vector<std::vector<int>> best(rows, std::vector<int>(cols, 1'000'000));
    std::vector<std::vector<Point>> parent(rows, std::vector<Point>(cols, {-1, -1}));

    best[start.x][start.y] = 0;
    open.push({start.x, start.y, 0, h(start.x, start.y)});

    while (!open.empty()) {
        auto [x, y, g, f] = open.top();
        open.pop();
        if (closed[x][y]) continue;  // an older, worse entry
        closed[x][y] = true;

        if (x == goal.x && y == goal.y) {
            std::vector<Point> path;
            for (Point p = goal; p.x != -1; p = parent[p.x][p.y]) path.push_back(p);
            std::reverse(path.begin(), path.end());
            return path;
        }

        for (auto [dx, dy] : {Point{1, 0}, {-1, 0}, {0, 1}, {0, -1}}) {
            const int nx = x + dx, ny = y + dy;
            if (nx < 0 || ny < 0 || nx >= rows || ny >= cols) continue;
            if (grid[nx][ny] || g + 1 >= best[nx][ny]) continue;
            best[nx][ny] = g + 1;
            parent[nx][ny] = {x, y};
            open.push({nx, ny, g + 1, g + 1 + h(nx, ny)});
        }
    }
    return {};  // no path
}

int main() {
    Grid grid{{0, 1, 0, 0},
              {0, 1, 0, 1},
              {0, 0, 0, 0}};
    for (auto [x, y] : a_star(grid, {0, 0}, {0, 3})) {
        std::cout << '(' << x << ',' << y << ") ";
    }
}
```
