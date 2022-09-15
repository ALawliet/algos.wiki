this has weird case cases for `r` and `return l - 1`

Your goal is to obtain k ribbons of all the same positive integer length. You are allowed to throw away any excess ribbon as a result of cutting.

Return the maximum possible positive integer length that you can obtain k ribbons of, or 0 if you cannot obtain k ribbons of the same length

```python
class Solution(object):
    def maxLength(self, ribbons: List[int], k: int) -> int:
            if sum(ribbons) < k: return 0 # not possible even if we cut in 1 
            
            l = 1
            r = max(ribbons) + 1 # + 1 for the stupid 99999->100000 edge case
            
            while l < r: 
                m = (l + r) // 2
                cuts = sum([r // m for r in ribbons])
                if not cuts < k: # too many cuts, we need bigger cuts
                    l = m + 1
                else: # too little cuts, we need smaller cuts
                    r = m
            return l - 1
            
            # while l < r: 
            #     m = (l + r) // 2
            #     cuts = sum([r // m for r in ribbons])
            #     if not cuts >= k: # too many
            #         r = m
            #     else: # too little
            #         l = m + 1
            # return r - 1
```