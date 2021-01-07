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
        for i, c in enumerate(word):
            if c != '.':
                if c not in cur.children:
                    return False
                
                cur = cur.children[c]

            elif c == '.':
                for neighbor_c in cur.children.values():
                    if self.dfs(neighbor_c, word[i+1:]):
                        return True
                return False
            
        return cur.word
        

    def search(self, word: str) -> bool:
        """
        Returns if the word is in the data structure. A word could contain the dot character '.' to represent any one letter.
        """
        return self.dfs(self.root, word)
        

```