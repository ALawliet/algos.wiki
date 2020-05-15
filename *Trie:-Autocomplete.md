```
you are given a prefix and a list of words, return all the words that would match

'do'
['dog','dark','cat','door','dodge']
```
```
use trie, get to the prefix O(k), then DFS to return the words O(n)
O(k) + O(n)
```

```python
class Node:
    def __init__(self, children, is_word):
        self.children = children
        self.is_word = is_word

class Solution:
    def __init__(self):
        self.trie = Node({}, False)

    def build(self, words):
        for w in words:
            curr = self.trie
            for c in w:
                if not c in curr.children:
                    curr.children[c] = Node({}, False)
                curr = curr.children[c]
            curr.is_word = True

    def autocomplete(self, prefix):
        curr = self.trie
        # first get to the end of the prefix
        for c in prefix:
            if not c in curr.children:
                return []
            curr = curr.children[c]
        # then DFS
        return self.find_words(curr, prefix)

    def find_words(self, node, prefix):
        words = []
        if node.is_word:
            words += [prefix]
        for c in node.children:
            words += self.find_words(node.children[c], prefix + c)
        return words

s = Solution()
s.build(['dog', 'dark', 'cat', 'door', 'dodge'])
print(s.autocomplete('do'))
# ['dog', 'door', 'dodge']
```