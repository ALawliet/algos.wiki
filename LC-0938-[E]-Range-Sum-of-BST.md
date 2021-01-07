doesn't have to be in-order but it's nice because:
```
x > L
L <= x <= R
x < R
```

```python
class Solution:
    def rangeSumBST(self, root: TreeNode, L: int, R: int) -> int:
        self.sum = 0
        
        def dfs(node):
            if not node.left and not node.right:
                if L <= node.val <= R:
                    self.sum += node.val
                return
            
            if node.left:
                dfs(node.left)

            if L <= node.val <= R:
                self.sum += node.val
                
            if node.right:
                dfs(node.right)
        
        dfs(root)
        return self.sum
```

```python
class Solution:
    def rangeSumBST(self, root: TreeNode, L: int, R: int) -> int:
        if not root: return 0
        
        self.sum = 0

        if root.val > L:
            self.sum += self.rangeSumBST(root.left, L, R)

        if L <= root.val <= R:
            self.sum += root.val 

        if root.val < R:
            self.sum += self.rangeSumBST(root.right, L, R)    
            
        return self.sum
```