```python
class Solution:
    def closestValue(self, root: TreeNode, target: float) -> int:
        self.closest = math.inf
        def dfs(root, value):
            if not root: return
            min_diff = abs(self.closest - target)
            new_diff = abs(root.val - target)
            if new_diff < min_diff:
                self.closest = root.val
            if target < root.val:
                dfs(root.left, target)
            if target > root.val:
                dfs(root.right, target)
        dfs(root, target)
        return self.closest
```