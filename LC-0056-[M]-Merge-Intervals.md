```python
res[-1][1] = max(res[-1][1], i[1])

# or

last = res.pop()
merged = [last[0], max(last[1], i[1])] # extend end
res.append(merged)
```

```python
class Solution:
    def merge(self, intervals: List[List[int]]) -> List[List[int]]:
        res = []

        intervals = sorted(intervals, key=lambda i: i[0])

        for i in intervals:
            if res and i[0] <= res[-1][1]:
                res[-1][1] = max(res[-1][1], i[1])
            else:
                res.append(i)

        return res
```