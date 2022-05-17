```python
class Solution:
    def validWordAbbreviation(self, word: str, abbr: str) -> bool:
        i, j = 0, 0
        while i < len(word) and j < len(abbr):
            if abbr[j].isalpha():
                if word[i] !=  abbr[j]:
                    return False
                i += 1
                j += 1
            else: # abbr[j].isdigit()
                if abbr[j] == '0':
                    return False
                skip = ''
                while j < len(abbr) and abbr[j].isdigit():
                    skip += abbr[j]
                    j += 1
                i += int(skip)
        return i == len(word) and j == len(abbr)
```