- check valid by counting parens
- BFS to generate next level that consists of nodes with a parens removed with a set to prevent duplicates
- return the answer when we have a level that has a valid node (cause it is the minimum to remove that will also contain the rest of the valid nodes)
---

```python
class Solution:
    def removeInvalidParentheses(self, s):
        def isValid(s):
            count = 0
            for p in s:
                if p == '(':
                    count += 1
                elif p == ')':
                    count -= 1
                    if count < 0: return False
            return count == 0

        valid = []
        level = {s}
        while not valid:
            #valid = list(filter(isValid, level))
            for s in level:
                if isValid(s):
                    valid.append(s)
            if valid: return valid
            #level = {s[:i] + s[i+1:] for s in level for i in range(len(s))}
            nextlevel = set()
            for s in level:
                for i in range(len(s)):
                    nextlevel.add(s[:i] + s[i+1:])
            level = nextlevel
```