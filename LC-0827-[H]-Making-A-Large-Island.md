![](https://s3-lc-upload.s3.amazonaws.com/users/votrubac/image_1525310120.png)

```
O(n^2)
```

```python
class Solution(object):
    def largestIsland(self, grid):
        n_rows, n_cols = len(grid),len(grid[0])
        
        # dfs to get area and set color
        def dfs(r, c, color):
            if 0 <= r < n_rows and 0 <= c < n_cols and grid[r][c] == 1:
                grid[r][c] = color
                return 1 \
                    + dfs(r+1, c, color) \
                    + dfs(r-1, c, color) \
                    + dfs(r, c+1, color) \
                    + dfs(r, c-1, color)
            else:
                return 0
        
        # tag all islands with different color
        color_to_area = {}
        color = 1 #
        for r in range(n_rows):
            for c in range(n_cols):
                if grid[r][c] == 1:
                    color += 1 #
                    color_to_area[color] = dfs(r, c, color)
        
        # get color of cell
        def get_color(r, c):
            if 0 <= r < n_rows and 0 <= c < n_cols and grid[r][c] > 1: #
                return grid[r][c]
            else:
                return 0
            
        # check all cell == 0
        color_to_area[0] = 0
        max_area = max(color_to_area.values())
        for r in range(n_rows):
            for c in range(n_cols):
                if grid[r][c] == 0:
                    color_set = set([
                        get_color(r+1, c),
                        get_color(r-1, c),
                        get_color(r, c+1),
                        get_color(r, c-1)
                    ])
                    
                    # get max area if we swapped to sum the adjacent islands
                    max_area = max(max_area, 1 + sum([color_to_area[color] for color in color_set]))
        
        return max_area
```