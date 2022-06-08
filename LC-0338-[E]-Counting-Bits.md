```python
class Solution:
    def countBits(self, n: int) -> List[int]:
        T = [0] * (n + 1)
        offset = 1
        
        for i in range(1, n + 1):
            if offset * 2 == i:
                offset = i
            T[i] = 1 + T[i - offset]
            
        return T
```