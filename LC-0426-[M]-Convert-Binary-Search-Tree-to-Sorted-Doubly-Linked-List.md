this is a boundary walk, not top-down or bottom-up, because you have to keep track of the predecessor

when you hit the left bottom, the parent will get the pred as info, then pass it down to the right

```python
"""
# Definition for a Node.
class Node:
    def __init__(self, val, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right
"""

class Solution:
    def treeToDoublyList(self, root: 'Node') -> 'Node':
        fake = TreeNode('sentinel')
        self.pred = fake
        
        def dfs(node):
            if node.left:
                dfs(node.left)
            
            self.pred.right = node
            node.left = self.pred
            self.pred = node
                
            if node.right:
                dfs(node.right)
                
        if not root: return None
        dfs(root)
        head = fake.right
        self.pred.right = head
        head.left = self.pred
        return head
        
```