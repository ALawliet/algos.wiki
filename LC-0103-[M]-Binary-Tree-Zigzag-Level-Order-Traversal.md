```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, x):
#         self.val = x
#         self.left = None
#         self.right = None
from collections import deque

class Solution:
    def zigzagLevelOrder(self, root: TreeNode) -> List[List[int]]:
        if not root: return []

        res = []
        Q = deque([root])
        ltr = True

        while Q:
            level_size = len(Q)
            level = deque()

            for _ in range(level_size):
                node = Q.popleft()

                # if ltr: level.append(node.val)
                # else: level.appendleft(node.val)
                level.append(node.val)
  
                if node.left:
                    Q.append(node.left)
                if node.right:
                    Q.append(node.right)'

            l = list(level)
            if not ltr: l.reverse()
            res.append(l)
            ltr = not ltr

        return res
```