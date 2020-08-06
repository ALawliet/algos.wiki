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