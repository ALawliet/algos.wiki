![](https://www.cs.cmu.edu/~fp/courses/15122-f10/recitations/images/bst-ranges.png)

```python
class Solution:
    def largestBSTSubtree(self, root: TreeNode) -> int:    
        if not root: return 0
        
        if self.isBST(root, -inf, inf):
            return self.count(root)
        
        return max(self.largestBSTSubtree(root.left), self.largestBSTSubtree(root.right))
    
    def isBST(self, node, _min, _max):
        if not node: return True

        if not _min < node.val < _max: return False

        return self.isBST(node.left, _min, node.val) and self.isBST(node.right, node.val, _max)
    
    def count(self, node):
        if not node: return 0

        return 1 + self.count(node.left) + self.count(node.right)
```

```python
class Solution:
    def largestBSTSubtree(self, root: TreeNode) -> int:
        def dfs(node):
            if not node:
                return 0, inf, -inf
            
            l, l_min, l_max = dfs(node.left)
            r, r_min, r_max = dfs(node.right)
            
            if l_max < node.val < r_min:
                return l + r + 1, min(l_min, node.val), max(r_max, node.val)
            else:
                return max(l, r), -inf, inf
        
        return dfs(root)[0]
```