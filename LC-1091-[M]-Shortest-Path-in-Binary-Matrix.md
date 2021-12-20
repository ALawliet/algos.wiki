```python
DIRS = [[1,0], [-1,0], [0,1], [0,-1], [-1,-1], [1,1], [1,-1], [-1,1]]

class Solution:
    def shortestPathBinaryMatrix(self, grid: List[List[int]]) -> int:
        n = len(grid)
        
        if grid[0][0] or grid[n-1][n-1]:
          return -1
    
        Q = deque([(0, 0, 1)]) # indice, dist
        seen = set([0, 0])
        
        while Q:
          r, c, dist = Q.popleft()
        
          if r == n - 1 and c == n - 1:
            return dist
        
          for dr, dc in DIRS: 
            nr = r + dr
            nc = c + dc
            if 0 <= nr < n and 0 <= nc < n:
              if (nr, nc) not in seen and grid[nr][nc] == 0:
                seen.add((nr, nc))
                Q.append((nr, nc, dist + 1))
                
        return -1
```