the BST property is 
```
L < x < R
where as you go down L, the next R up must be min(x, R)
where as you down R, the next L up must be max(L, x)

```

```python
class Solution(object):
    def isValidBST(self, root, lo=float('-inf'), hi=float('inf')):
        if not root:
            return True

        if not lo < root.val < hi:
            return False
        
        return self.isValidBST(root.left, lo, min(root.val, hi)) and self.isValidBST(root.right, max(lo, root.val), hi)
```