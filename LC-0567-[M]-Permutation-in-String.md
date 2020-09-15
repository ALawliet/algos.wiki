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

```python
from collections import Counter

def find_permutation(str1, pattern):
  l, matched = 0, 0
  freq = Counter(pattern)

  # our goal is to match all the characters from the 'char_frequency' with the current window
  # try to extend the range [window_start, window_end]
  for r in range(len(str1)):
    if str1[r] in freq:
      # decrement the frequency of matched character
      freq[str1[r]] -= 1
      if freq[str1[r]] == 0:
        matched += 1

    if matched == len(freq):
      return True

    # shrink the window by one character
    if r >= len(pattern) - 1:
      l += 1
      if str1[l] in freq:
        if freq[str1[l]] == 0:
          matched -= 1
        freq[str1[l]] += 1

  return False
```