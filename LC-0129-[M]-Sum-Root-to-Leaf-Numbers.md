```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def sumNumbers(self, root: TreeNode) -> int:
        return self.helper(root, 0)
    
    def helper(self, node, pathSum):
        if node is None:
            return 0
        pathSum = 10 * pathSum + node.val
        if node.left is None and node.right is None:
            return pathSum
        return self.helper(node.left, pathSum) + self.helper(node.right, pathSum)

```