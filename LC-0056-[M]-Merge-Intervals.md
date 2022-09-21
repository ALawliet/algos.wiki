merge (OVERLAPPING) intervals

sort by starts, check cur start against last res end, merge the ends

```python
res[-1][1] = max(res[-1][1], x[1])

# or

last_interval = res.pop()
merged_interval = [last_interval[0], max(last_interval[1], cur_interval[1])] # extend end
res.append(merged_interval)
```

```python
class Solution:
    def merge(self, intervals: List[List[int]]) -> List[List[int]]:
        res = []

        intervals.sort(key=lambda start_end: start_end[0])

        for x in intervals:
            start, end = x
            if res and start <= res[-1][1]:         # cur start is before last end (overlap)
                res[-1][1] = max(res[-1][1], end) # last end is stretched to max of cur end or last end
            else:
                res.append(x)

        return res
```