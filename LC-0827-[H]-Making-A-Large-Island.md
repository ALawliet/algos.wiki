![](https://s3-lc-upload.s3.amazonaws.com/users/votrubac/image_1525310120.png)

use colors to track different DFS paths without them interfering with each other and being counted twice

1. find the area of each color with a number of islands/DFS approach on the islands and store in hash table that also handles OOB
2. write a helper function to get the color of a cell that also handles OOB
3. DFS on the no islands and see check merging them with a colored island

```
O(n^2)
```

```python
NO_ISLAND = 0
ISLAND = 1
COLOR_ISLAND = 1 # > 1

DIRS = [(1,0),(-1,0),(0,1),(0,-1)]

class Solution(object):
    def largestIsland(self, grid):
        n_rows, n_cols = len(grid),len(grid[0])
        
        # dfs to get area and set color
        def dfs(r, c, color):
            if 0 <= r < n_rows and 0 <= c < n_cols and grid[r][c] == ISLAND:
                grid[r][c] = color # fill color
                area = 0
                for dr, dc in DIRS:
                    nr = r + dr
                    nc = c + dc
                    area += dfs(nr, nc, color)
                # return 1 + dfs(r+1,c,color) + dfs(r-1,c,color) + dfs(r,c+1,color) + dfs(r,c-1,color) # append area
                return area + 1 # + the current cell
            else:
                return 0
        
        # tag all islands with different color
        color_to_area = {0: NO_ISLAND}
        color = COLOR_ISLAND # why do we start at 1? because 1 means it's an island, so > 1 means its color was set
        for r in range(n_rows):
            for c in range(n_cols):
                if grid[r][c] == ISLAND:
                    color += 1 # then immediately tag 2?
                    color_to_area[color] = dfs(r, c, color)
        
        # helper function to get color of cell while checking for OOB
        def get_color(r, c):
            if 0 <= r < n_rows and 0 <= c < n_cols: #and grid[r][c] > 1: # if it's inbounds and has a color set so we can only merge those
                return grid[r][c] # filled from the first step
            else:
                return 0
            
        # check all cell == 0 that was not colored
        # color_to_area[0] = NO_ISLAND
        max_area = max(color_to_area.values())
        for r in range(n_rows):
            for c in range(n_cols):
                if grid[r][c] == 0:
                    # it has to be a set so we don't count multiple paths
                    color_set = set()
                    for dr, dc in DIRS:
                        nr = r + dr
                        nc = c + dc
                        color = get_color(nr, nc)
                        color_set.add(color)
                        # color_set = set([
                        #     get_color(r+1, c),
                        #     get_color(r-1, c),
                        #     get_color(r, c+1),
                        #     get_color(r, c-1)
                        # ])
                    
                    # get max area if we swapped to sum the adjacent islands changed at most a 0 to a 1
                    max_area = max(max_area, 1 + sum([color_to_area[color] for color in color_set]))
        
        return max_area
```