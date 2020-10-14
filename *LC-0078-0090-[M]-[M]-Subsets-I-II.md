![](https://s3.ap-south-1.amazonaws.com/afteracademy-server-uploads/print-all-subsets-of-a-given-set-recursion-tree-9bbcd4be963c54c8.jpg)

```python
class Solution:
    def subsets(self, nums: List[int]) -> List[List[int]]:
        def helper(idx, soFar):
            if idx == len(nums):
                coll.append(soFar)
            else:
                helper(idx + 1, soFar) # exclude
                helper(idx + 1, soFar + [nums[idx]]) # include
            
        coll = []
        helper(0, [])
        return coll
```

```
time:
each digit we have 2 decisions, so the branching factor is 2, depth of tree is n number of digits, so 2^n
O(2^n)

space:
how many possible strings 2^n
immutable data structure n^2 creating a new string each level
O(2^n*n + n^2)
```

```python
class Solution:
    def subsets(self, nums: List[int]) -> List[List[int]]:
        subsets = []
        subsets.append([])
        for i in range(len(nums)):
            for j in range(len(subsets)):
                new_subset = subsets[j].copy()
                new_subset.append(nums[i])
                subsets.append(new_subset)
        return subsets
```

```python
class Solution:
    def subsetsWithDup(self, nums: List[int]) -> List[List[int]]:
        nums.sort()
        subsets = []
        subsets.append([])
        s, e = 0, 0
        for i in range(len(nums)):
            s = 0
            if i > 0 and nums[i] == nums[i-1]:
                s = e+1
            e = len(subsets) - 1
            for j in range(s, e+1):
                new_subset = subsets[j].copy()
                new_subset.append(nums[i])
                subsets.append(new_subset)
        return subsets
```