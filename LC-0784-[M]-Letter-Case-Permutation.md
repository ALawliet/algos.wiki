```python
class Solution:
    def letterCasePermutation(self, S: str) -> List[str]:
        coll = []
        self.helper(S, 0, '', coll)
        return coll
    
    def helper(self, input, idx, soFar, coll):
        if idx == len(input):
            coll.append(soFar)
        else:
            if input[idx].isdigit():
                self.helper(input, idx + 1, soFar + input[idx], coll)
            elif input[idx].isalpha():
                self.helper(input, idx + 1, soFar + input[idx].upper(), coll)
                self.helper(input, idx + 1, soFar + input[idx].lower(), coll)
```