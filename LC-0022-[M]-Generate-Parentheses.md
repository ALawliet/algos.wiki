```python
class Solution:
    def generateParenthesis(self, n: int) -> List[str]:
        def backtrack(soFar, numLeft, numRight):
            # base case: we used all the parens and it's even for both l and r
            if len(soFar) == 2 * n:
                coll.append(soFar)
                return
            
            # the most ( we can have is n
            if numLeft < n:
                helper(soFar + '(', numLeft + 1, numRight)

            # we can add ) to close a pair if there is more l than r
            if numLeft > numRight:
                backtrack(soFar + ')', numLeft, numRight + 1)
                
        coll = []
        helper('', 0, 0)
        return res
```