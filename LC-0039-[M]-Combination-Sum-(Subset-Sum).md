a combination is a subset because order doesn't matter for both

```python
class Solution:
    def combinationSum(self, candidates: List[int], target: int) -> List[List[int]]:
        def helper(path):
            if sum(path) == target:
                if sorted(path) not in coll:
                    coll.append(sorted(path))
            elif sum(path) > target:
                return
            else:
                for i in candidates:
                    helper(path + [i])
        
        coll = []
        helper([])
        return coll
```

but the trick to get uniques without double sorting is to sort just once at the beginning then keep track of the start index we used so we can scan for any frequency of that first then completely move on to the next digit
```python
class Solution:
    def combinationSum(self, candidates: List[int], target: int) -> List[List[int]]:
        def helper(target, idx, path):
            if target == 0:
                coll.append(path)
            elif target < 0:
                return
            else:
                for i in range(idx, len(candidates)):
                    helper(target - candidates[i], i, path + [candidates[i]]) # i because we use many times
        
        coll = []
        candidates.sort()
        helper(target, 0, [])
        return coll
```