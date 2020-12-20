non-graph DFS

---

```python
class Solution:
    def generateParenthesis(self, n: int) -> List[str]:
        def branch(path, L, R):
            # base case: we used all the parens and it's even for both L and R
            if len(path) == 2*n:
                combinations.append(path)
                return
            
            # the most ( we can have is n
            if L < n:
                branch(path + '(', L + 1, R)

            # we can add ) to close a pair if we opened an L without an R
            if L > R:
                branch(path + ')', L, R + 1)
                
        combinations = []
        branch('', 0, 0)
        return combinations
```