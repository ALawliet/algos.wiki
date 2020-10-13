```python
class Solution:
    def generateParenthesis(self, n: int) -> List[str]:
        def branch(soFar, L, R):
            # base case: we used all the parens and it's even for both L and R
            if len(soFar) == 2*n:
                coll.append(soFar)
                return
            
            # the most ( we can have is n
            if L < n:
                branch(soFar + '(', L + 1, R)

            # we can add ) to close a pair if we opened an L without an R
            if L > R:
                branch(soFar + ')', L, R + 1)
                
        coll = []
        branch('', 0, 0)
        return coll
```