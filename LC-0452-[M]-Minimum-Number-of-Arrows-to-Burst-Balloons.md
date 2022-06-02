greedy overlapping intervals problem but we sort by end instead of start because we want to shoot as many possible instead of use as few meeting rooms

https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/discuss/93735/A-Concise-Template-for-%22Overlapping-Interval-Problem%22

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

sort by end
```python
class Solution(object):
    def findMinArrowShots(self, points):
        """
        :type points: List[List[int]]
        :rtype: int
        """
        points = sorted(points, key = lambda x: x[1])
        res, end = 0, -float('inf')
        for interval in points:
            if interval[0] > end:
                res += 1
                end = interval[1]
        return res
```

sort by start
```python
def findMinArrowShots(self, points):
        ret, shoot = 0, float('inf')
        for s, e in sorted(points, reverse=True):
            if shoot > e:
                shoot = s
                ret += 1
        return ret
```