```
HAT
  cur, prefix + suffix
  H, AT
  A, HT
  T, HA
```



```python
class Solution:
    def permute(self, nums: List[int]) -> List[List[int]]:
        def helper(soFar, nums):
            if not nums:
                coll.append(soFar)
            else:
                for i in range(len(nums)):
                    prefix, suffix = nums[:i], nums[i+1:]
                    cur = nums[i]
                    helper(soFar + [cur], prefix + suffix)
        coll = []
        helper([], nums)
        return coll
```