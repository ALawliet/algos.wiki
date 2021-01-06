- this is a boundary walk, not top-down or bottom-up, because you have to keep track of the predecessor
- when you hit the left bottom, the parent will get the pred as info, then pass it back up to the right
- it's simpler to think of this as just an inorder traversal, without leaves, while keeping track of a predecessor, starting off with a dummy

![](https://leetcode.com/problems/convert-binary-search-tree-to-sorted-doubly-linked-list/Figures/426/process.png)

![](https://blog.mrinalini.dev/img/binary-search-tree-to-sorted-doubly-linked-list.png)

---

```python
class Solution(object):
    head = None
    tail = None # prev

    def treeToDoublyList(self, root):
        if not root: return None
        
        self.inorder(root)
        
        self.head.left = self.tail
        self.tail.right = self.head
        
        return self.head

    def inorder(self, node):
        if not node: return
        
        self.inorder(node.left)
        
        if self.tail:
            # at tail = prev
            node.left = self.tail
            self.tail.right = node
        else:
            # at head
            self.head = node
        self.tail = node
        
        self.inorder(node.right)
```

```python
class Solution:
    def treeToDoublyList(self, root: 'Node') -> 'Node':
        if not root: return None

        self.tail = dum = TreeNode(-1)
        
        def dfs(node):
            if node.left:
                dfs(node.left) # go all the way left first (1)
            
            node.left = self.tail
            self.tail.right = node # connect the pred to the current node (dum <-> 1)
            self.tail = node

            if node.right:
                dfs(node.right) # then we can go back up and go right (dum <-> 1 <-> 2)
                
        dfs(root)
        
        head = dum.right

        head.left = self.tail # connect head<->tail (1 <-> 5)
        self.tail.right = head

        return head
```