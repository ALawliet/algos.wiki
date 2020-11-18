sliding window

---

```python
class Solution:
    def lengthOfLongestSubstringKDistinct(self, s: str, k: int) -> int:
        char_to_count = Counter()
        l = 0
        max_len = 0
        for r in range(len(s)):
            char_to_count[s[r]] += 1
            while len(char_to_count) > k:
                char_to_count[s[l]] -= 1
                if char_to_count[s[l]] == 0: del char_to_count[s[l]]
                l += 1
            max_len = max(max_len, r - l + 1)
        return max_len
```