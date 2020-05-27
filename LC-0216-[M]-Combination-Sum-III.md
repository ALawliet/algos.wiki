```python
class Solution:
    def combinationSum3(self, k: int, n: int) -> List[List[int]]:
        def helper(target, idx, path):
            if target == 0 and len(path) == k:
                coll.append(path)
                return
            elif target < 0:
                return
            else:
                for i in range(idx, 10):
                    helper(target - i, i + 1, path + [i])
        
        coll = []
        helper(n, 1, [])
        return coll
```