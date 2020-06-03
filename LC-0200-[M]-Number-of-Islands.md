same as number of connected components 
just with a built-in visited check and neighbor list with the grid

```python
class Solution:
    def numIslands(self, grid: List[List[str]]) -> int:
        def dfs(grid, r, c):
            # here anything that's not '1' acts as not relevant or visited already
            if 0 <= r < len(grid) and 0 <= c < len(grid[0]) and grid[r][c] == '1':
                grid[r][c] = 'v'
                dfs(grid, r+1, c)
                dfs(grid, r-1, c)
                dfs(grid, r, c+1)
                dfs(grid, r, c-1)

        if not grid: return 0
        num_components = 0
        for r in range(len(grid)):
            for c in range(len(grid[0])):
                if grid[r][c] == '1':
                    num_components += 1
                    dfs(grid, r, c)
        return num_components
            
    def numIslands2(self, grid: List[List[str]]) -> int:
        def sink(r, c):
            if 0 <= r < len(grid) and 0 <= c < len(grid[0]) and grid[r][c] == '1':
                grid[r][c] = 'v'
                list(map(sink, (r+1, r-1, r, r), (c, c, c+1, c-1)))
                return 1
            return 0
        return sum(sink(r, c) for r in range(len(grid)) for c in range(len(grid[0])))

```