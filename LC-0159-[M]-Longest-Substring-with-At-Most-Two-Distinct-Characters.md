```python
class Solution:
    def lengthOfLongestSubstringTwoDistinct(self, s: str) -> int:
          char_to_counts = collections.defaultdict(int)

          max_len = 0

          l = 0
          for r in range(len(s)):
              l_char = s[l]
              r_char = s[r]
            
              char_to_counts[r_char] += 1

              if len(char_to_counts) > 2:
                char_to_counts[l_char] -= 1
                if not char_to_counts[l_char]:
                  del char_to_counts[l_char]
                l += 1
                
              max_len = max(max_len, r - l + 1)

          return max_len
```