in reservoir sampling, we want to maintain the chance of selecting other vs. selecting 0 as the sample size grows
```
if we have 1,2,3,3,3, select 3
i=2, reservoir=[0], we have a 1/1 chance to select 0
i=3, reservoir=[0,1], we have a 1/1 * 1/2 = 1/2 chance to select other, 1/2 chance to select 0
i=4, reservoir=[0,1,2], we have a 1/1 * 1/2 * 2/3 = 1/3 chance to select other, a 1/3 chance to select 0
```

```python
class Solution:

    def __init__(self, nums):
        self.nums = nums

    def pick(self, target):
        res = None
        k = 0
        for i, x in enumerate(self.nums):
            if x == target:
                k += 1
                if random.randint(1, k) == k:
                    res = i
        return res
```
