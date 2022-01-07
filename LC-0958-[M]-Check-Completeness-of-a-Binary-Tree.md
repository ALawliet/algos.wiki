BFS

```
4 nodes in a row, depth 3 = pos 0,1,2,3
8 nodes in a row, depth 4 = pos 0,1,2,3,4,5,6,7

left (depth, pos) -> (depth + 1, pos * 2)
right (depth, pos) -> (depth + 1, pos * 2 + 1)

completeness = left-justified -> last node position is equal to len of nodes
```

use `while level < len(Q):` so we can skip the last level and check it at the end

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def isCompleteTree(self, root: TreeNode) -> bool:
        Q = [ (root, 1) ] # pos
        level = 0
        
        while level < len(Q):
            node, count = Q[level]
            level += 1

            if node.left:
                Q.append( (node.left, 2 * count) )
            if node.right:
                Q.append( (node.right, 2 * count + 1) )
                
        return Q[-1][1] == len(Q)
```