```python
class Solution:
    def customSortString(self, order: str, s: str) -> str:        
        counter = Counter(s)
        # print(counter)
        res = []
        
        for c in order:
            if c in counter:
                freq = counter[c]
                res += c*freq
                counter.pop(c) # del counter[c]
                
        for c, freq in counter.items():
            res += c*freq
        # print(res)
        
        return ''.join(res)
```