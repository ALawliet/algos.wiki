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

```python
class Solution2(object):
    def lcaDeepestLeaves(self, root):
        """
        :type root: TreeNode
        :rtype: TreeNode
        """
        return self.postorder(root)[0]
        
    def postorder(self, root):
        if not root:
            return None, 0

        n1, l1 = self.postorder(root.left)
        n2, l2 = self.postorder(root.right)
        
        if l1 > l2:
            return n1, l1 + 1
        elif l2 > l1:
            return n2, l2 + 1
        else:
            return root, l1 + 1
```