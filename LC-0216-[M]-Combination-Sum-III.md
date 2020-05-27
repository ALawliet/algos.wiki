```python
class Solution:
    def combinationSum3(self, k: int, n: int) -> List[List[int]]:
        def helper(target, startidx, path):
            if target == 0:
              if len(path) == k:
                coll.append(path)
            elif target < 0:
                return
            else:
                for i in range(startidx, 10):
                    helper(target - i, i + 1, path + [i])
        
        coll = []
        helper(n, 1, [])
        return coll
```