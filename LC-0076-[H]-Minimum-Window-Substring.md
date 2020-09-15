```python
class Solution:
    def minWindow(self, s: str, t: str) -> str:
        char_to_count = Counter(t)
        t_len_to_find = len(t)
        min_window = ''
        
        l = 0
        for r in range(len(s)):
          # 1. CHOOSE TO APPROACH CONDITION

          # if we see target letter, decrease the total target letter len remaining
          if char_to_count[s[r]] > 0: t_len_to_find -= 1 # -Step A

          # decrease letter count for current letter
          # if not target, count just becomes -ve
          char_to_count[s[r]] -= 1 # -Step B

          # if all letters in target are found
          while t_len_to_find == 0: # 2. THE CONDITION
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
            if char_to_count[s[l]] > 0: t_len_to_find += 1 # +Step A

            l += 1

        return min_window
```
```python
class Solution:
    def minWindow(self, s: str, t: str) -> str:
        char_to_count = Counter(t)
        t_len_to_find = len(t)
        min_window = ''
        l = 0
        for r in range(len(s)):
          if char_to_count[s[r]] > 0:
            t_len_to_find -= 1
          char_to_count[s[r]] -= 1
          while t_len_to_find == 0:
            window_len = r - l + 1
            if not min_window or window_len < len(min_window):
              min_window = s[l:r+1]
            char_to_count[s[l]] += 1
            if char_to_count[s[l]] > 0:
              t_len_to_find += 1
            l += 1
        return min_window
```