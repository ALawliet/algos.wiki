```python
class Solution:
    def minWindow(self, s: str, t: str) -> str:
        char_to_count = Counter(t)
        len_t_remaining = len(t)
        min_window = ''
        
        l = 0
        for r in range(len(s)):
          # 1. CHOOSE TO APPROACH CONDITION

          # if we see target letter, decrease the total target letter len remaining
          if char_to_count[s[r]] > 0:
            len_t_remaining -= 1 # -Step A

          # decrease letter count for current letter
          # if not target, count just becomes -ve
          char_to_count[s[r]] -= 1 # -Step B

          # if all letters in target are found
          while len_t_remaining == 0: # 2. THE CONDITION HAS BEEN MET
            window_len = r - l + 1
            if not min_window or window_len < len(min_window):
              # found a new smaller window
              min_window = s[l:r+1]

            # 3. UNCHOOSE TO UNDO THE CONDITION

            # count the current letter back
            char_to_count[s[l]] += 1 # +Step B

            # if all target letters have been seen (start of this loop)
            # and now if we see another target letter with count > 0
            # increase target len to be found back, break out of the loop
            if char_to_count[s[l]] > 0:
              len_t_remaining += 1 # +Step A

            l += 1

        return min_window
```
```python
class Solution:
    def minWindow(self, s: str, t: str) -> str:
        freq = Counter(t)
        remaining = len(t)
        min_window = ''
        l = 0

        for r in range(len(s)):
          cl = s[r]
          if freq[cr] > 0: # A
            remaining -= 1
          freq[cr] -= 1 # B

          while not remaining:
            if not min_window or (r - l + 1) < len(min_window):
              min_window = s[l:r+1]

            cl = s[l]
            # opposite order
            freq[cl] += 1 # B
            if freq[cl] > 0: # A
              remaining += 1

            l += 1

        return min_window
```