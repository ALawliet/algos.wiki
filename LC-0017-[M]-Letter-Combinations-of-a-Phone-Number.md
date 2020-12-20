non-graph DFS

---

```python
class Solution:
    def letterCombinations(self, digits: str) -> List[str]:
        phone = {
            '2':'abc', '3':'def',
            '4':'ghi', '5':'jkl', '6':'mno',
            '7':'pqrs', '8':'tuv', '9':'wxyz'
        }

        def branch(i, path):
            if len(path) == len(digits):
                combinations.append(path)
                return
            else:
                for digit in phone[digits[i]]:
                    branch(i + 1, path + digit)
                   
        combinations = [] 
        if not digits: return []
        branch(0, '')
        return combinations 
```