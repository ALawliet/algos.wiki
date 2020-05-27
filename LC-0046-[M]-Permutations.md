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
                    cur = nums[i]
                    prefix, suffix = nums[:i], nums[i+1:]
                    helper(soFar + [cur], prefix + suffix)

        coll = []
        helper([], nums)
        return coll
```