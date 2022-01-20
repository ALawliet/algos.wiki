```python
class TrieNode:
    def __init__(self):
        self.is_word = False
        self.child = dict()
        
class Trie:
    def __init__(self, words):
        self.words = words
        self.root = TrieNode()
        self.build_trie()
        
    def build_trie(self):    
        for word in self.words:
            self.add_word(word)
    
    def add_word(self, word):
        root = self.root
        for c in word:
            if c not in root.child:
                root.child[c] = TrieNode()
            root = root.child[c]
        
        root.is_word = True
        
    # def seach_word(self, word):
    #     root = self.root
    #     for c in word:
    #         if c not in root:
    #             return False
    #         root = root.child[c]
    #     return root.is_child
        
class Solution:
    def findWords(self, board: List[List[str]], words: List[str]) -> List[str]:
        """
        use trie to search the word
        
        TC: build trie + search in board
        
              O(NL) + O(mn(4^L)) 
              N = len(words), L = max length of word, m = len(board), n = len(board[0])
        """
        
        def dfs(r, c, root, part):
            if root.is_word:
                ans.append(part)
                
                # tricky part
                # prevet duplicate word found in board
                root.is_word = False
                
                # don't return for search word with prefix part string
                # return
            
            letter = board[r][c]
            board[r][c] = None
            for dx, dy in dirs:
                x, y = r + dx, c + dy
                if 0 <= x < m and 0 <= y < n and board[x][y] in root.child:
                    dfs(x, y, root.child[board[x][y]], part + board[x][y])
                
            board[r][c] = letter
            
        
        word_trie = Trie(words)
        word_root = word_trie.root
        ans = []
        dirs = [(1, 0), (-1, 0), (0, -1), (0, 1)]
        m, n = len(board), len(board[0])
        for r in range(m):
            for c in range(n):
                if board[r][c] in word_root.child:
                    dfs(r, c, word_root.child[board[r][c]], board[r][c])
        return ans
```

```python
class TrieNode():
    def __init__(self):
        self.children = collections.defaultdict(TrieNode)
        self.isWord = False
    
class Trie():
    def __init__(self):
        self.root = TrieNode()
    
    def insert(self, word):
        node = self.root
        for w in word:
            node = node.children[w]
        node.isWord = True
    
    def search(self, word):
        node = self.root
        for w in word:
            node = node.children.get(w)
            if not node:
                return False
        return node.isWord
    
class Solution(object):
    def findWords(self, board, words):
        res = []
        trie = Trie()
        node = trie.root
        for w in words:
            trie.insert(w)
        for i in xrange(len(board)):
            for j in xrange(len(board[0])):
                self.dfs(board, node, i, j, "", res)
        return res
    
    def dfs(self, board, node, i, j, path, res):
        if node.isWord:
            res.append(path)
            node.isWord = False
        if i < 0 or i >= len(board) or j < 0 or j >= len(board[0]):
            return 
        tmp = board[i][j]
        node = node.children.get(tmp)
        if not node:
            return 
        board[i][j] = "#"
        self.dfs(board, node, i+1, j, path+tmp, res)
        self.dfs(board, node, i-1, j, path+tmp, res)
        self.dfs(board, node, i, j-1, path+tmp, res)
        self.dfs(board, node, i, j+1, path+tmp, res)
        board[i][j] = tmp
```