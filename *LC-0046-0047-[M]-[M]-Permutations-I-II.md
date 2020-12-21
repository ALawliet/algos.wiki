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

same level seen cache to get rid of duplicates (a global cache won't work because it will throw out valid permutations)

```python
class Solution:
    def permuteUnique(self, nums: List[int]) -> List[List[int]]:
        def branch(path, nums):
            if not nums:
                permutations.append(path)
            else:
                seen = set() # same level
                for i in range(len(nums)):
                    if not nums[i] in seen:
                        branch(path + [nums[i]], nums[:i] + nums[i+1:])
                        seen.add(nums[i])

        permutations = []
        branch([], nums)
        return permutations 
```

```python
def permuteUnique(self, nums):
    res = []
    nums.sort()
    self.dfs(nums, [], res)
    return res
    
def dfs(self, nums, path, res):
    if not nums:
        res.append(path)
    else:
        for i in range(len(nums)):
            if i > 0 and nums[i] == nums[i-1]: continue
            self.dfs(nums[:i]+nums[i+1:], path+[nums[i]], res)
```