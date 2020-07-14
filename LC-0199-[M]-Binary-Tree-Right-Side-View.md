level-order traversal BFS and just append the rightmost -1 node at each level

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def rightSideView(self, root: TreeNode) -> List[int]:
        if not root: return []
        res = []
        Q = collections.deque([root])
        while Q:
            w = len(Q)
            for _ in range(w):
                node = Q.popleft()
                level = []
                level.append(node.val)
                if node.left:
                    Q.append(node.left)
                if node.right:
                    Q.append(node.right)
            res.append(level[-1])
        return res
```