add a seen cache just for each branch/path/level to get rid of duplicates (a global cache won't work because it will throw out permutations)

```python
class Solution:
    def permuteUnique(self, nums: List[int]) -> List[List[int]]:
        def helper(soFar, nums):
            if not nums:
                coll.append(soFar)
            else:
                seen = set()
                for i in range(len(nums)):
                    cur = nums[i]
                    prefix, suffix = nums[:i], nums[i+1:] ; remaining = prefix + suffix
                    if not cur in seen:
                        helper(soFar + [cur], remaining)
                        seen.add(cur)

        coll = []
        helper([], nums)
        return coll
```