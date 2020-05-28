```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def hasPathSum(self, root: TreeNode, sum: int) -> bool:
        def dfs(node, slatesum):
            if not node.left and not node.right:
                if slatesum + node.val == sum:
                    self.global_ans = True
                return
            if node.left:
                dfs(node.left, slatesum + node.val)
            if node.right:
                dfs(node.right, slatesum + node.val)
                
        if root is None: return False
        self.global_ans = False
        dfs(root, 0)
        return self.global_ans
```