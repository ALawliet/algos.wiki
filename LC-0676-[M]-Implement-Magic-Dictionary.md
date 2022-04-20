```python
from collections import defaultdict


class MagicDictionary(object):
    """
    section complexity
    K - length of search word
    w - average length of each_word in dic
    If counting the time for constructing string
    Time - O(K^2) for search since we create new string every time, which technically takes time K
    Space - O(Sum(w^2))

    If not counting the time for constructing string
    Time - O(K) for search
    Space - for build Sum(w)
    """
    def __init__(self):
        """
        Initialize your data structure here.
        """
        self.lookup = defaultdict(int)
        # key: the fuzzy word with star e.g. 'apple' => '*pple', 'a*ple', 'ap*le', 'app*e', 'appl*'
        # value: occurrence

    def buildDict(self, dictionary):
        """
        Build a dictionary through a list of words
        :type dict: List[str]
        :rtype: None
        """
        self.words = set(dictionary)
        for word in self.words:
            for candidate in self.candidates(word):
                self.lookup[candidate] += 1
        # print(self.lookup)

    def search(self, word):
        """
        Returns if there is any word in the trie that equals to the given word after modifying exactly one character
        :type word: str
        :rtype: bool
        """
        for candidate in self.candidates(word):
            if self.lookup[candidate] >= 2 or (self.lookup[candidate] == 1 and word not in self.words):
                return True
        return False

    def candidates(self, word):
        for i in range(len(word)):
            yield word[:i] + '*' + word[i+1:] # yield an iterator
```