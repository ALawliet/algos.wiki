```python
class Solution:
    def findAllConcatenatedWordsInADict(self, words: List[str]) -> List[str]:
        wordDict = set(words)
        
        @cache
        def canForm(word):
            for i in range(1, len(word)):
                prefix = word[:i] ; suffix = word[i:]
                if prefix in wordDict:
                    if suffix in wordDict or canForm(suffix):
                        return True
            return False
        
        return [word for word in words if canForm(word)]
```

```python
class Solution:
    def findAllConcatenatedWordsInADict(self, words: List[str]) -> List[str]:
        wordDict = set(words)
        cache = {}
        return [word for word in words if self._canForm(word, wordDict, cache)]

    def _canForm(self, word, wordDict, cache):
        if word in cache:
            return cache[word]
        for index in range(1, len(word)):
            prefix = word[:index]
            suffix = word[index:]
            if prefix in wordDict:
                if suffix in wordDict or self._canForm(suffix, wordDict, cache):
                    cache[word] = True
                    return True
            cache[word] = False
        return False
```

```python
input = ['cat','cats','dog','catsdog']
print(Solution().findAllConcatenatedWords(input))
# ['catsdog']
```
```
O(n*m^2) DP
```