naive solution (MLE)
```python
class Solution:
    def indexPairs(self, text: str, words: List[str]) -> List[List[int]]:
        res = []
        
        for word in words:
            i = 0
            while text.find(word,i) != -1:
                j = text.find(word,i)
                res.append( [j, j+len(word)-1] )
                i = j+len(word)-1
            
        res.sort()
        return res
```

```python
class TrieNode:
    def __init__(self):
        self.children, self.is_word = {}, False

    @staticmethod
    def construct_trie(words):
        root = TrieNode()
        for word in words:
            node = root
            for c in word:
                node.children.setdefault(c, TrieNode())
                node = node.children[c]
            node.is_word = True
        return root

class Solution:
    def indexPairs(self, text, words):
        res, trie = [], TrieNode.construct_trie(words)
        for l in range(len(text)):
            node = trie
            for r in range(l, len(text)):
                if text[r] not in node.children:
                    break
                node = node.children[text[r]]
                if node.is_word:
                    res.append((l, r))
        return res
```

```python
class TrieNode:
  def __init__(self):
    self.children = {}
    self.endWord = False

class Trie:
  def __init__(self):
    self.root = TrieNode()
  
  def insert(self, word):
    cur = self.root
    for c in word:
      if c not in cur.children:
        cur.children[c] = TrieNode()
      cur = cur.children[c]
    cur.endWord = True
  
  def contains(self, root, letter):
    return letter in root.children
    
class Solution:
  def indexPairs(self, text: str, words: List[str]) -> List[List[int]]:
    a = Trie()
    
    for word in words:
      a.insert(word)
    
    res = []
    
    for i in range(len(text)):
      j = i
      cur = a.root
      
      while j < len(text) and a.contains(cur, text[j]):
        cur = cur.children[text[j]]
        j += 1
        
        if cur.endWord:
          res.append([i, j-1])
        
    return res
```