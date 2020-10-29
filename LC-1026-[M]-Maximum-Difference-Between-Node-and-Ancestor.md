```python
class Solution:
    def maxAncestorDiff(self, root: TreeNode) -> int:
        def dfs(node, hi, lo):
            if not node: return hi - lo
            hi, lo = max(hi, node.val), min(lo, node.val)
            L = dfs(node.left, hi, lo)
            R = dfs(node.right, hi, lo)
            return max(L, R)
        return dfs(root, root.val, root.val)
```