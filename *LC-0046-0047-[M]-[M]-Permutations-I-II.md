![](https://miro.medium.com/max/1150/1*28F-GsfXbIPJzixHUAtIgQ.png)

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
                    prefix, suffix = nums[:i], nums[i+1:]
                    helper(soFar + [nums[i]], prefix + suffix)

        coll = []
        helper([], nums)
        return coll
```

```
O(n!)
```

add a seen cache just for level to get rid of duplicates (a global cache won't work because it will throw out permutations)

```python
class Solution:
    def permuteUnique(self, nums: List[int]) -> List[List[int]]:
        def helper(soFar, nums):
            if not nums:
                coll.append(soFar)
            else:
                seen_in_level_cache = set()
                for i in range(len(nums)):
                    if not nums[i] in seen:
                        prefix, suffix = nums[:i], nums[i+1:]
                        helper(soFar + [nums[i]], prefix + suffix)
                        seen_in_level_cache.add(nums[i])

        coll = []
        helper([], nums)
        return coll
```