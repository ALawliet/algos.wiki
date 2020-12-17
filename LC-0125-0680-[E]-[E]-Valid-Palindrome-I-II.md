- skip the invalids
- check palindrome with lowercase
- iterate pointers
---
```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        n = len(s)
        i, j = 0, n - 1
        
        while i < j:
            while i < j and not s[i].isalnum(): i += 1 # skip invalids
            while i < j and not s[j].isalnum(): j -= 1
                
            if s[i].lower() != s[j].lower(): return False
            
            i += 1 ; j -= 1
            
        return True
```

- use 2 pointers for palindrome, and recursively check if still palindrome if removed 1 letter at a time from each side
- helper function has same structure to main function just different return if no char match
```
T: O(n)
S: O(1)
```
---
```python
class Solution:
    def validPalindrome(self, s: str) -> bool:
        n = len(s)
        i, j = 0, n - 1
        while i < j:
            if s[i] == s[j]:
                i += 1 ; j -= 1
            else:
                return self.isValid(s, i+1, j) or self.isValid(s, i, j-1)
        return True
    
    def isValid(self, s, i, j):
        while i < j:
            if s[i] == s[j]:
                i += 1 ; j -= 1
            else:
                return False
        return True
```