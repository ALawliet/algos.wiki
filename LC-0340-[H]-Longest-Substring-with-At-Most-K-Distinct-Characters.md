sliding window + char freq hashmap

---

```python
class Solution:
    def lengthOfLongestSubstringKDistinct(self, s: str, k: int) -> int:
        char_to_count = Counter()
        l = 0
        max_len = 0

        for r in range(len(s)):
            L, R = s[l], s[r]

            # do, move r
            char_to_count[R] += 1

            # cond met, undo, move l
            if len(char_to_count) > k:
                char_to_count[L] -= 1
                if char_to_count[L] == 0: del char_to_count[L]
                l += 1

            max_len = max(max_len, r - l + 1)

        return max_len
```