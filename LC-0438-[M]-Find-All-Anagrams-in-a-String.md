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

```python
def find_permutation(str1, pattern):
  l, matched = 0, 0
  freq = Counter(pattern)

  res = []
  # our goal is to match all the characters from the 'char_frequency' with the current window
  # try to extend the range [window_start, window_end]
  for r in range(len(str1)):
    if str1[r] in freq:
      # decrement the frequency of matched character
      freq[str1[r]] -= 1
      if freq[str1[r]] == 0:
        matched += 1

    if matched == len(freq):
      res.append(l)

    # shrink the window by one character
    if r >= len(pattern) - 1:
      l += 1
      if str1[l] in freq:
        if freq[str1[l]] == 0:
          matched -= 1
        freq[str1[l]] += 1

  return res
```