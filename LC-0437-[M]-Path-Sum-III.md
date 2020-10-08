```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def pathSum(self, root: TreeNode, S: int) -> int:
        return self.helper(root, S, [])
        
    def helper(self, node, S, path):
        if node is None: return 0
        path.append(node.val)
        pathCount, pathSum = 0, 0
        for i in reversed(path):
            pathSum += i
            if pathSum == S:
                pathCount += 1
        pathCount += self.helper(node.left, S, path)
        pathCount += self.helper(node.right, S, path)
        path.pop()
        return pathCount
            
```