```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def diameterOfBinaryTree(self, root: TreeNode) -> int:
        def dfs(node):
            if not node.left and not node.right:
                return 0
            
            LH = RH = 0
            mydia = 0
            if node.left:
                LH = dfs(node.left)
                mydia += LH + 1
            if node.right:
                RH = dfs(node.right)
                mydia += RH + 1
                
            myheight = max(LH, RH) + 1
            if mydia > self.global_ans:
                self.global_ans = mydia
            return myheight
        
        if not root: return 0
        self.global_ans = 0
        dfs(root)
        return self.global_ans
```