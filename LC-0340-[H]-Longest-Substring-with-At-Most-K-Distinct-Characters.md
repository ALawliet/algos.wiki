sliding window + char freq hashmap

---

```python
class Solution:
    def lengthOfLongestSubstringKDistinct(self, s: str, k: int) -> int:
        c_to_count = Counter()
        l = 0
        max_len = 0

        for r in range(len(s)):
            cl, cr = s[l], s[r]

            # do, move r
            c_to_count[cr] += 1

            # exceeds, undo, move l
            if len(c_to_count) > k:
                c_to_count[cl] -= 1
                if c_to_count[cl] == 0: del char_to_count[cl]
                l += 1

            max_len = max(max_len, r - l + 1)

        return max_len
```