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