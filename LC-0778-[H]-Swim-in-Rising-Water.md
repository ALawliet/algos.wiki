Dijkstra's is just BFS with a min heap, but instead of finding the shortest path, we want to find the path with min height

time is max height to get to the end

t: O(n^2logn) average

```python
from queue import PriorityQueue

DIRS = ([0,1],[0,-1],[1,0],[-1,0])

class Solution:
    def swimInWater(self, grid: List[List[int]]) -> int:
        N = len(grid)
        
        minH = PriorityQueue()
        minH.put( [grid[0][0], 0, 0] )  # (time/max-height, r, c)
        
        visited = set()
        visited.add( (0, 0) )
        
        while minH:
            t, r, c = minH.get()
            visited.add( (r, c) )
                
            if r == N-1 and c == N-1:
                return t
                
            for dr, dc in DIRS:
                nr, nc = r + dr, c + dc
                    
                if 0 <= nr < N and 0 <= nc < N and (nr, nc) not in visited:
                    minH.put( [max(t, grid[nr][nc]), nr, nc] )
                    visited.add( (nr, nc) )
                
```