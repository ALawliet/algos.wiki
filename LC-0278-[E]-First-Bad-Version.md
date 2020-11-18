binary search leftmost

---

```python
class Solution:
    def firstBadVersion(self, n):
        l = 0
        r = n
        while l < r:
            m = (l + r) // 2
            if not isBadVersion(m):
                l = m + 1
            else:
                r = m
        return l
```