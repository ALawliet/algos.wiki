```python
class Solution:
    def permute(self, nums: List[int]) -> List[List[int]]:
        def helper(nums, soFar):
            if not nums:
                coll.append(soFar)
            else:
                for i in range(len(nums)):
                    prefix, suffix = nums[:i], nums[i+1:]
                    cur = nums[i]
                    helper(prefix + suffix, soFar + [cur])

        coll = []
        helper(nums, [])
        return coll
```