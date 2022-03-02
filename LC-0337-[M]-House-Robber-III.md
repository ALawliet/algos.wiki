```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def rob(self, root: Optional[TreeNode]) -> int:
        # return pair: [withRoot, withoutRoot]
        def postorder(root):
            if not root:
                return [0, 0]
        
            leftPair = postorder(root.left)
            rightPair = postorder(root.right)
            
            withRoot = root.val + leftPair[1] + rightPair[1] # we can't take adjacent
            withoutRoot = max(leftPair)  + max(rightPair) # we have options to skip and choose
            
            return [withRoot, withoutRoot]
        
        return max(postorder(root))
```