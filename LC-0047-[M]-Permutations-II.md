add a cache for each path to get rid of duplicates

```python
class Solution:
    def permuteUnique(self, nums: List[int]) -> List[List[int]]:
        def helper(soFar, nums):
            if not nums:
                coll.append(soFar)
            else:
                cache = set()
                for i in range(len(nums)):
                    cur = nums[i]
                    prefix, suffix = nums[:i], nums[i+1:] ; remaining = prefix + suffix
                    if not cur in cache:
                        helper(soFar + [cur], remaining)
                        cache.add(cur)

        coll = []
        helper([], nums)
        return coll
```