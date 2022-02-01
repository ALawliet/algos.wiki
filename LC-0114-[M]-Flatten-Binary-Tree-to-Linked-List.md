preorder is: root - left - right, so this reverse preorder: right - left - root

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def flatten(self, root: Optional[TreeNode]) -> None:
        """
        Do not return anything, modify root in-place instead.
        """
    def __init__(self):
        self.prev = None

    def flatten(self, root):
        if not root: return None
        
        # right
        self.flatten(root.right)

        # left
        self.flatten(root.left)

        # root
        root.right = self.prev
        root.left = None
        self.prev = root
```