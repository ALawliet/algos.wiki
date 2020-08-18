each number can only be used once so we either exclude or sort and skip dupes

the important difference to Combination Sum I is looping to create many branches for all the numbers vs. just include/exclude and moving to the next idx

```python
class Solution:
    def combinationSum2(self, candidates: List[int], target: int) -> List[List[int]]:
        def helper(target, idx, path):
            if target == 0:
                if path not in coll:
                    coll.append(path)
            elif idx == len(candidates):
                return
            elif target < 0:
                return
            else:
                helper(target, idx + 1, path)
                helper(target - candidates[idx], idx + 1, path + [candidates[idx]])
        
        coll = []
        candidates.sort()
        helper(target, 0, [])
        return coll
```

or we can skip dupes cause it's sorted

```python
class Solution:
    def combinationSum2(self, candidates: List[int], target: int) -> List[List[int]]:
        def helper(target, startidx, path):
            if target == 0:
                coll.append(path)
            elif target < 0:
                return
            else:
                for i in range(startidx, len(candidates)):
                    if i > idx and candidates[i] == candidates[i-1]: continue # skip dupes
                    helper(target - candidates[i], i + 1, path + [candidates[i]]) # i + 1 because we can only use once
        
        coll = []
        candidates.sort()
        helper(target, 0, [])
        return coll
```