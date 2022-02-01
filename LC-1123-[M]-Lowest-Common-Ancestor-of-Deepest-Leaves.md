```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def lcaDeepestLeaves(self, root: Optional[TreeNode]) -> Optional[TreeNode]:
        self.lca = None
        self.max_depth = 0
        
        def postorder(node, d):
            self.max_depth = max(self.max_depth, d)
            
            if not node:
                return d
            
            L = postorder(node.left, d + 1)
            R = postorder(node.right, d + 1)
            
            if L == R == self.max_depth:
                self.lca = node
                
            return max(L, R)
        
        postorder(root, 0)
        return self.lca
```