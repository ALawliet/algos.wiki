sliding window + char freq hashmap

---

```python
class Solution:
    def lengthOfLongestSubstringKDistinct(self, s: str, k: int) -> int:
        c_to_freq = Counter()
        l = 0
        max_len = 0

        for r in range(len(s)):
            cl, cr = s[l], s[r]

            # do, move r
            c_to_freq[cr] += 1

            # exceeds, undo, move l
            if len(c_to_freq) > k:
                c_to_freq[cl] -= 1
                if c_to_freq[cl] == 0: del c_to_freq[cl]
                l += 1

            max_len = max(max_len, r - l + 1)

        return max_len
```