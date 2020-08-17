start from gates 0, use traversal to fill nearby rooms with distances, and return if (r, c) is OOB or has smaller distance filled.

```python
class Solution(object):
    def wallsAndGates(self, rooms):
        def bfs(r, c):
            Q = collections.deque([(r+1, c, 1), (r-1, c, 1), (r, c+1, 1), (r, c-1, 1)])
            while Q:
                nr, nc, dist = Q.popleft()
                if nr < 0 or nr >= len(rooms) or nc < 0 or nc >= len(rooms[0]): continue
                if rooms[nr][nc] <= dist: continue # the next value is already smaller
                rooms[nr][nc] = dist
                Q += [(nr+1, nc, dist+1), (nr-1, nc, dist+1), (nr, nc+1, dist+1), (nr, nc-1, dist+1)]
        
        if not rooms: return 
        for r in range(len(rooms)):
            for c in range(len(rooms[0])):
                if rooms[r][c] == 0:
                    bfs(r, c)
```