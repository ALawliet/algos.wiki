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
        chance = 0 # chance to occur
        for i in range(len(self.nums)):
            if self.nums[i] == target:
                chance += 1 # with possible duplicates 
                roll = random.randint(1, chance) # maintain chance as sample size grows
                if roll == chance:
                    res = i
        return res


# Your Solution object will be instantiated and called as such:
# obj = Solution(nums)
# param_1 = obj.pick(target)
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
