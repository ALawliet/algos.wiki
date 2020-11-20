- this is a boundary walk, not top-down or bottom-up, because you have to keep track of the predecessor
- when you hit the left bottom, the parent will get the pred as info, then pass it back up to the right
- it's simpler to think of this as just an inorder traversal, without leaves, while keeping track of a predecessor, starting off with a dummy

---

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
        if not root: return None

        self.pred = fake = TreeNode('fake')
        
        def dfs(node):
            if node.left:
                dfs(node.left) # go all the way left first (1)
            
            self.pred.right = node # connect the pred to the current node (fake <-> 1)
            node.left = self.pred
            self.pred = node
                
            if node.right:
                dfs(node.right) # then we can go back up and go right (fake <-> 1 <-> 2)
                
        dfs(root)

        head = fake.right
        self.pred.right = head
        head.left = self.pred # connect head<->tail (1 <-> 5)

        return head
```
![](https://blog.mrinalini.dev/img/binary-search-tree-to-sorted-doubly-linked-list.png)