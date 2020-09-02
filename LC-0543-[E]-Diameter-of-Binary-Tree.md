- inverted-V where the final diameter is the max of the / and \ paths
- global problem: max diameter
- local problem: max height

```python
class Solution:
    def diameterOfBinaryTree(self, root: TreeNode) -> int:
        if not root: return 0
        self.diameter = 0
        
        def dfs(node):
            if not node.left and not node.right: return 0
            
            left_height = right_height = 0
            diameter = 0
            if node.left:
                left_height = dfs(node.left)
                diameter += left_height + 1
            if node.right:
                right_height = dfs(node.right)
                diameter += right_height + 1
                
            height = max(left_height, right_height) + 1
            self.diameter = max(self.diameter, diameter)
            return height
        
        dfs(root)
        return self.diameter
```