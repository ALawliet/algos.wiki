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
                    cur = nums[i]
                    prefix, suffix = nums[:i], nums[i+1:]
                    remaining = prefix + suffix # except i
                    helper(soFar + [cur], remaining)

        coll = []
        helper([], nums)
        return coll
```

```
O(n!)
```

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
                    prefix, suffix = nums[:i], nums[i+1:]
                    remaining = prefix + suffix # except i
                    if not cur in seen:
                        helper(soFar + [cur], remaining)
                        seen.add(cur)

        coll = []
        helper([], nums)
        return coll
```