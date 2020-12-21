![](https://miro.medium.com/max/1150/1*28F-GsfXbIPJzixHUAtIgQ.png)

```
HAT
  cur = nums[i] | prefix + suffix = rest
  H               + AT
  A               H + T
  T               HA +

the rest gets smaller by 1 char at a time until empty
```

```
T: O(n!)
```

---

```python
class Solution:
    def permute(self, nums: List[int]) -> List[List[int]]:
        def helper(path, nums):
            if not nums:
                permutations.append(path)
            else:
                for i in range(len(nums)):
                    cur = nums[i]
                    prefix, suffix = nums[:i], nums[i+1:]
                    rest = prefix + suffix
                    branch(path + cur, rest)

        permutations = []
        branch([], nums)
        return permutations
```

add a seen cache just for level to get rid of duplicates (a global cache won't work because it will throw out valid permutations)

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