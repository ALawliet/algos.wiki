like merge intervals

```python
class Solution:
    def summaryRanges(self, nums: List[int]) -> List[str]:
        res = []
        for x in nums:
            if res and res[-1][1] == x-1:
                res[-1][1] = x
            else:
                res.append([x,x])
        return [f'{str(a)}->{str(b)}' if a!=b else str(a) for a,b in res]
```