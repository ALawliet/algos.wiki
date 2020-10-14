```python
class Solution(object):
    def generateAbbreviations(self, word):
        """
        :type word: str
        :rtype: List[str]
        """
        def helper(word, pos, cur, count, result):
            if len(word) == pos:
                # Once we reach the end, append current to the result
                result.append(cur + str(count) if count > 0 else cur)
            else:
                # Skip current position, and increment count
                helper(word, pos + 1, cur, count + 1, result)
                # Include current position, and zero-out count
                helper(word, pos + 1, cur + (str(count) if count > 0 else '') + word[pos], 0, result)

        result = []
        helper(word, 0, '', 0, result)
        return result
```

```python
class Solution:
    def generateAbbreviations(self, word: str) -> List[str]:
      def abbreviate(soFar):
        res = ''
        count = 0
        for i in soFar:
          if i == '_':
            count += 1
          else:
            if count > 0:
              res += str(count)
              count = 0
            res += i
        if count:
          res += str(count)
        return res

      def helper(idx, soFar):
        if idx == len(word):
          coll.append(abbreviate(soFar))
          return

        helper(idx + 1, soFar + word[idx])
        helper(idx + 1, soFar + '_')

      coll = []
      helper(0, '')
      return coll
```