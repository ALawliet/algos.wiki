```
HAT
  cur, prefix + suffix = remaining
  H, AT
  A, HT
  T, HA

the remaining gets smaller by 1 char at a time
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
                    prefix, suffix = nums[:i], nums[i+1:] ; remaining = prefix + suffix
                    helper(soFar + [cur], remaining)

        coll = []
        helper([], nums)
        return coll
```

````
O(n!)
```