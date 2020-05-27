```python
class Solution:
    def letterCasePermutation(self, S: str) -> List[str]:
        def helper(idx, soFar):
            if idx == len(S):
                coll.append(soFar)
            else:
                cur = S[idx]
                if S[idx].isalpha():
                    helper(idx + 1, soFar + cur.upper())
                    helper(idx + 1, soFar + cur.lower())
                elif cur.isdigit():
                    helper(idx + 1, soFar + cur)
        
        coll = []
        helper(0, '')
        return coll
```

```
- Time Complexity
  - # of calls * amount of work/call
- Space complexity
  - Explicit (collector) + 
  - Implicit (stack)

O(2^n+1 * n)
```