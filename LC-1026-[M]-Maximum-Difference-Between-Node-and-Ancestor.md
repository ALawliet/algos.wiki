```python
class Solution:
    def maxAncestorDiff(self, root: TreeNode) -> int:
        def dfsBU(node, hi, lo):
            if not node: return hi - lo
            hi, lo = max(hi, node.val), min(lo, node.val)
            L = dfsBU(node.left, hi, lo)
            R = dfsBU(node.right, hi, lo)
            return max(L, R)
        return dfsBU(root, root.val, root.val)
```