- binary search using top-left and bot-right values
- check bisected row sum < k

---

```python
class Solution:
    def kthSmallest(self, matrix: List[List[int]], k: int) -> int:
        l, r = matrix[0][0], matrix[-1][-1] # top-left, bot-right
        while l < r:
            m = (l + r) // 2
            bisect_row_sum = sum(bisect.bisect(row, m) for row in matrix)
            # print(m, bisect_row_sum)
            if bisect_row_sum < k:
                l = m + 1
            else:
                r = m
        return l
```