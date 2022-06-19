```python
class Solution:
    def numDistinct(self, s: str, t: str) -> int:
        @cache
        def dp(i, j) -> int:
            if j == len(t):
                return 1
            if i == len(s): # we exhausted the source without matching the target
                return 0
            
            delete = dp(i+1, j) # we delete from the source, but still have to find the char in the target
            skip = dp(i+1, j+1) # we can increment both source and target
            if s[i] == t[j]:
                res = delete + skip
            else:
                res = delete
            return res
        
        return dp(0, 0)
```