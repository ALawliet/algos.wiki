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

        coll = []
        def helper(idx, soFar):
            if len(soFar) == len(digits):
                coll.append(soFar)
                return
            else:
                for i in phone[digits[idx]]:
                    helper(idx + 1, soFar + i)
                    
        if not digits: return []
        helper(0, '')
        return coll
```