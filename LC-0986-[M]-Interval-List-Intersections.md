- overlap is the max of starts and min of ends
- check we're comparing a lower start to a higher end before appending to result
- move past the interval with lower end because it could only have intersected with the other interval with higher end i.e. we already used that intersection for this pair

---

![](https://assets.leetcode.com/uploads/2019/01/30/interval1.png)
```
Input: firstList = [[0,2],[5,10],[13,23],[24,25]], secondList = [[1,5],[8,12],[15,24],[25,26]]
Output: [[1,2],[5,5],[8,10],[15,23],[24,24],[25,25]]
```

```python
class Solution:
    def intervalIntersection(self, A: List[List[int]], B: List[List[int]]) -> List[List[int]]:
        intersections = []
        a = b = 0

        while a < len(A) and b < len(B):
            lo = max(A[i][0], B[j][0])
            hi = min(A[i][1], B[j][1])

            if lo <= hi:
                intersections += [lo, hi],

            if A[i][1] < B[j][1]:
                a += 1
            else:
                b += 1

        return intersections 
```