sliding window hashmap

```python
class Solution:
    def findAnagrams(self, s: str, p: str) -> List[int]:
        res = []
        p_count = Counter(p)
        s_count = Counter(s[:len(p)-1])
        for r in range(len(p)-1, len(s)):
            s_count[s[r]] += 1
            l = r - len(p) + 1
            if s_count == p_count: res.append(l)
            s_count[s[l]] -= 1
            if s_count[s[l]] == 0: del s_count[s[l]]
        return res
```

```python
class Solution:
    def findAnagrams(self, s: str, p: str) -> List[int]:
        freq1 = Counter(p)
        freq2 = Counter(s[:len(p)])
        res = []
        if freq2 == freq1: res.append(0)
        l = 0
        for r in range(len(p), len(s)):
            freq2[s[r]] += 1
            freq2[s[l]] -= 1
            if freq2[s[l]] == 0: del freq2[s[l]]
            l += 1
            if freq2 == freq1: res.append(l)
        return res
```