```python
class TrieNode():
    def __init__(self):
        self.word = False
        self.children = {}

class WordDictionary:

    def __init__(self):
        """
        Initialize your data structure here.
        """
        self.root = TrieNode()
        

    def addWord(self, word: str) -> None:
        """
        Adds a word into the data structure.
        """
        cur = self.root
        for c in word:
            if c not in cur.children:
                cur.children[c] = TrieNode()
            cur = cur.children[c]
        cur.word = True
        

    def dfs(self, cur, word):
        for i in range(len(word)):
            c = word[i]
            if c == '.':
                for neighbor in cur.children:
                    if self.dfs(cur.children[neighbor], word[i+1:]): return True
                return False
            elif c not in cur.children:
                return False
            cur = cur.children[c]
        return cur.word
        

    def search(self, word: str) -> bool:
        """
        Returns if the word is in the data structure. A word could contain the dot character '.' to represent any one letter.
        """
        return self.dfs(self.root, word)
        


# Your WordDictionary object will be instantiated and called as such:
# obj = WordDictionary()
# obj.addWord(word)
# param_2 = obj.search(word)
```