```python
class Solution:
    def rangeSumBST(self, root: TreeNode, L: int, R: int) -> int:
        self.sum = 0
        
        def dfs(node):
            if not node.left and not node.right:
                if L <= node.val <= R:
                    self.sum += node.val
                return
            
            if L <= node.val <= R:
                self.sum += node.val
            
            if node.left:
                dfs(node.left)
                
            if node.right:
                dfs(node.right)
        
        dfs(root)
        return self.sum
```

```python
class Solution:
    def rangeSumBST(self, root, L, R):
        self.sum = 0
        return self.inorder(root, 0, L, R)
            
    def inorder(self, root, value, L, R):
        if not root: return

        self.sum = self.inorder(root.left, value, L, R)

        if L <= root.val <= R:
            self.sum += root.val

        self.sum = self.inorder(root.right, value, L, R)

        return value
```