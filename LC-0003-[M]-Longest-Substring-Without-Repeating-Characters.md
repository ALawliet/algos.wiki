> A substring is a contiguous sequence of characters within a string. For instance, "**the best of**" is a substring of "It was **the best of** times". This is not to be confused with subsequence, which is a generalization of substring.

after seeing "longest" one might think of dynamic programming, but after seeing "substring" which must be a contiguous sequence (one right after another) it points to sliding window

```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        char_to_lastseenindex = {} # holds the last index of that character seen so far

        max_len = 0
        
        l = 0
        for r in range(len(s)):
            r_char = s[r]

            # only enter the condition to move left window pointer if duplicate was found and it is after or on where we started testing a new substring from l
            seenbefore_and_incurrentwindow = r_char in char_to_lastseenindex and l <= char_to_lastseenindex[r_char]
            
            if seenbefore_and_incurrentwindow:
                l = char_to_lastseenindex[r_char] + 1 # move past the duplicate so we can check the next substring
            else:
                max_len = max(max_len, r - l + 1) # extend the window

            char_to_lastseenindex[r_char] = r

        return max_len
```