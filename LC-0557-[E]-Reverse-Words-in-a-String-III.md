```python
class Solution:
    def reverseWords(self, s):
        return ' '.join(s.split()[::-1])[::-1]

    def reverseWords(self, s):
        return ' '.join(x[::-1] for x in s.split())
```