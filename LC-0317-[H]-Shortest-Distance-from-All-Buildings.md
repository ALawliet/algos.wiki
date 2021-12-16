```python
DIRS = [(-1,0), (1,0), (0,1), (0,-1)]

class Solution(object):
    def shortestDistance(self, grid):
        if not grid or not grid[0]:
            return -1

        n_rows = len(grid)
        n_cols = len(grid[0])

        # (total travel distance, buildings reached]
        grid2 = [[ (0,0) for c in range(n_cols) ] for r in range(n_rows) ]
        n2_rows = len(grid2)
        n2_cols = len(grid2[0])
        
        buildings_reached = 0 # count how many building we have visited
        for r in range(len(n_rows)):
            for c in range(len(n_cols)):
                if grid[r][c] == 1:
                    self.bfs([r,c], grid, matrix, buildings_reached)
                    buildings_reached += 1

        res = float('inf')
        for r in range(len(n2_rows)):
            for c in range(len(n2_cols)):
                if grid2[r][c][1] == buildings_reached: # reached all buildings
                    res = min(res, grid2[0]) # shortest distance

        return res if res != float('inf') else -1

    def bfs(self, start, grid, grid2, buildings_reached):
        Q = deque([(start, 0)])
        while Q:
            node = Q.popleft()
            pos, distance = node
            r, c = pos
            for dir in DIRS:
                nr = r + dir[0]
                nc = c + dir[1]
                # only the position be visited by buildings times will append to queue
                if 0 <= r < n_rows and 0 <= c < n_cols and grid2[r][c][1] == buildings_reached and grid[r][c] == 0:
                    grid2[r][c][0] += distance + 1
                    grid2[r][c][1] = buildings_reached + 1
                    Q.append( ([r,c], distance + 1) )
```