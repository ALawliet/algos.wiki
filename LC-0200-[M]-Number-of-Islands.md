same as number of connected components 
just with a built-in visited check and neighbor list with the grid
the dfs in this case "sinks" the islands and marks them visited

```
if r < 0 or c < 0 or r >= len(grid) or c >= len(grid[0]) or grid[r][c] != '1': return
if 0 <= r < len(grid) and 0 <= c < len(grid[0]) and grid[r][c] == '1': # keep going
```

```python
class Solution:
    def numIslands(self, grid: List[List[str]]) -> int:
        def dfs(r, c):
            # here anything that's not '1' acts as not relevant or visited already
            inbounds = 0 <= r < len(grid) and 0 <= c < len(grid[0])
            connected = grid[r][c] == '1'
            if inbounds and connected:
                grid[r][c] = 0 # sink/mark visited
                dfs(r+1, c)
                dfs(r-1, c)
                dfs(r, c+1)
                dfs(r, c-1)

        num_components = 0
        for r in range(len(grid)):
            for c in range(len(grid[0])):
                if grid[r][c] == '1':
                    num_components += 1
                    dfs(r, c)
        return num_components
```
```python
class Solution:
    def numIslands(self, grid: List[List[str]]) -> int:
        def dfs(r, c):
            if 0 <= r < len(grid) and 0 <= c < len(grid[0]) and grid[r][c] == '1':
                grid[r][c] = 'v'
                list(map(dfs, 
                         (r+1, r-1, r, r),
                         (c, c, c+1, c-1)
                        ))
                return 1
            return 0
        return sum(dfs(r, c) for r in range(len(grid)) for c in range(len(grid[0])))
```