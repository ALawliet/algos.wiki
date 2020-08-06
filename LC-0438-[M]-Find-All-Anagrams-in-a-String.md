sliding window hashmap

```python
class Solution:
    def findAnagrams(self, s, p):
        res = []
        r = len(p) - 1
        p_count = Counter(p)
        s_count = Counter(s[:r])
        for l in range(r, len(s)):
            s_count[s[l]] += 1
            start = l-len(p) + 1
            if s_count == p_count: res.append(start)
            s_count[s[start]] -= 1
            if s_count[s[start]] == 0: del s_count[s[start]]
        return res
```