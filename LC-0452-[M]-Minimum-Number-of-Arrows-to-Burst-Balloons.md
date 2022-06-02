greedy overlapping intervals problem but we sort by end instead of start because we want to shoot as many possible instead of use as few meeting rooms

```python
class Solution:
    def findMinArrowShots(self, points: List[List[int]]) -> int:
        points = sorted(points, key=lambda x: x[1]) # sort by end
        shot = float('-inf')
        ans = 0
        # shoot rightmost
        for p in points:
            if p[0] <= shot <= p[1]:
                continue
            else:
                ans += 1
                shot = p[1] # last end shot
        return ans
```