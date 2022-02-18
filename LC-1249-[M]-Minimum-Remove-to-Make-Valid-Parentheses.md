intuitive? Y

(NOT a recursion/backtracking/DP problem but the classic stack problem!)

- invalid open indexes stack, invalid close indexes stack
- push opens
- on close, pop open if there is one, else push close
- combine the lone opens and closes indexes, and return the string without them

```
T: O(n)
S: O(n)

there is a S: O(1) solution if you just count but it's probably not needed
```

---

```python
class Solution:
    def minRemoveToMakeValid(self, s: str) -> str:
        l, r = [], []
        
        for i, x in enumerate(s):
            if x == '(':
                l.append(i)
            elif x == ')':
                if l:
                    l.pop()     # valid, close a pair
                else:
                    r.append(i) # invalid
        
        lonely = set(l + r) # you don't really need a set but it speeds up time

        return [x for i, x in enumerate(s) if i not in lonely]
```