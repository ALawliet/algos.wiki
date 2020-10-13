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