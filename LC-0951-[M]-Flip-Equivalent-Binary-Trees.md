```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def flipEquiv(self, r1: Optional[TreeNode], r2: Optional[TreeNode]) -> bool:
        # 1. check root nodes
        if not r1 or not r2:
            return not r1 and not r2
        
        # both root nodes not null, check if equal
        if r1.val != r2.val:
            return False
        
        # 2. check subtrees
        # both root nodes are equal, check if subtrees are equal
        equal = self.flipEquiv(r1.left, r2.left) and self.flipEquiv(r1.right, r2.right)
        
        # subtrees not equal, try flipping subtrees
        flippable = self.flipEquiv(r1.left, r2.right) and self.flipEquiv(r1.right, r2.left)
        
        return equal or flippable
```