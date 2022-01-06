prereq: [2sum sorted](https://github.com/codewithsenpai/algos/wiki/LC-0167-%5BE%5D-Two-Sum-II---Input-array-is-sorted)
***

```python
class Solution:
    def threeSum(self, nums: List[int]) -> List[List[int]]:
        res = []
        nums.sort()
        n = len(nums)
        target_sum = 0

        for i in range(n - (3-1)): # 3 for 3Sum
            if i > 0 and nums[i] == nums[i-1]: continue

            l = i + 1
            r = n - 1

            while l < r: # 2Sum
                s = nums[i] + nums[l] + nums[r]
                target_diff = target_sum - s

                if target_diff == 0:
                    res.append( (nums[i], nums[l], nums[r]) )
                    while l < r and nums[l] == nums[l+1]: l += 1
                    while l < r and nums[r] == nums[r-1]: r -= 1
                    l += 1; r -= 1

                elif target_diff > 0:
                    l += 1

                elif target_diff < 0:
                    r -= 1

        return res
```


```python
class Solution:
    def threeSum(self, nums: List[int]) -> List[List[int]]:
        res = []
        nums.sort()
        n = len(nums)

        for i in range(n - (3-1)): # 3 for 3Sum
            if i > 0 and nums[i] == nums[i-1]: continue

            l = i + 1
            r = n - 1

            while l < r: # 2Sum
                s = nums[i] + nums[l] + nums[r]

                if s == 0:
                    res.append( (nums[i], nums[l], nums[r]) )
                    while l < r and nums[l] == nums[l+1]: l += 1
                    while l < r and nums[r] == nums[r-1]: r -= 1
                    l += 1; r -= 1

                elif s < 0:
                    l += 1

                elif s > 0:
                    r -= 1

        return res
```
```
T: O(n^2)
```