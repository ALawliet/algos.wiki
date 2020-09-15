```python
class Solution:
    def checkInclusion(self, s1: str, s2: str) -> bool:
        freq1 = Counter(s1)
        freq2 = Counter(s2[:len(s1)])
        if freq2 == freq1: return True
        l = 0
        for r in range(len(s1), len(s2)):
            freq2[s2[r]] += 1
            freq2[s2[l]] -= 1
            if freq2[s2[l]] == 0: del freq2[s2[l]]
            l += 1
            if freq2 == freq1: return True
        return False
```