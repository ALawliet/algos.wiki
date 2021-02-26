```python
class Solution:
    def canPermutePalindrome(self, s: str) -> bool:
        # return sum(v % 2 for v in collections.Counter(s).values()) < 2

        counter = collections.Counter(s)
        
        odd = 0
        
        for count in counter.values():
            if count % 2:
                odd += 1
            
            if odd > 1:
                return False
        
        return True
```