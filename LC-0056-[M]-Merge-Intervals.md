sort by starts, check cur start against last res end, merge the ends

```python
res[-1][1] = max(res[-1][1], x[1])

# or

last = res.pop()
merged = [last[0], max(last[1], x[1])] # extend end
res.append(merged)
```

```python
class Solution:
    def merge(self, intervals: List[List[int]]) -> List[List[int]]:
        res = []

        intervals.sort(key=lambda x: x[0])

        for x in intervals:
            if res and x[0] <= res[-1][1]:
                res[-1][1] = max(res[-1][1], x[1]) # max end
            else:
                res.append(x)

        return res
```