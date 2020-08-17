start from gates 0, use traversal to fill nearby rooms with distances, and return if (r, c) is OOB or has smaller distance filled.

```python
class Solution(object):
    def wallsAndGates(self, rooms: List[List[int]]) -> None:
        if not rooms: return []
        
        R, C = len(rooms), len(rooms[0])
        Q = collections.deque()
        
        for r in range(R):
            for c in range(C):
                if rooms[r][c] == 0:
                    Q.append((r, c))

        while Q:
            r, c = Q.popleft()
            for dr, dc in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
                nr = r + dr
                nc = c + dc
                if 0 <= nr < R and 0 <= nc < C and rooms[nr][nc] > rooms[r][c]:
                    rooms[nr][nc] = rooms[r][c] + 1
                    Q.append((nr, nc))
```