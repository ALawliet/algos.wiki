```python
class Solution:
    def generateParenthesis(self, n: int) -> List[str]:
        def backtrack(s, numLeft, numRight):
            # base case: we used all the parens and it's even for both l and r
            if len(s) == 2 * n:
                res.append(s)
                return
            
            # the most ( we can have is n
            if numLeft < n:
                backtrack(s + '(', numLeft + 1, numRight)

            # we can add ) to close a pair if there is more l than r
            if numLeft > numRight:
                backtrack(s + ')', numLeft , numRight + 1)
                
        res = []
        backtrack('', 0, 0)
        return res
```