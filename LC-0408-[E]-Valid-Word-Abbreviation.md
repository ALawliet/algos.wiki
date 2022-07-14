```python
class Solution:
    def validWordAbbreviation(self, word: str, abbr: str) -> bool:
        w = 0
        a = 0

        while w < len(word) and a < len(abbr):
            if abbr[a].isalpha():
                if word[w] != abbr[a]:
                    return False
                w += 1
                a += 1

            else: # abbr[a].isdigit()
                # edge case
                if abbr[a] == '0':
                    return False

                # count the number of skips with a
                skipNum = ''
                while a < len(abbr) and abbr[a].isdigit():
                    skipNum += abbr[a]
                    a += 1

                # add the skips to word w
                w += int(skipNum)

        return w == len(word) and a == len(abbr)
```