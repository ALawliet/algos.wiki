- inverted-V where the final diameter is the max of the / and \ height paths
- global problem: max diameter
- local problem: max height

---

```python
class Solution:
    def diameterOfBinaryTree(self, root: TreeNode) -> int:
        def dfs(node):
            if not node.left and not node.right:
                return 0
            
            lh = rh = 0
            diameter = 0
            if node.left:
                lh = dfs(node.left)
                diameter += lh + 1
            if node.right:
                rh = dfs(node.right)
                diameter += rh + 1
                
            h = max(lh, rh) + 1
            self.Diameter = max(self.Diameter, diameter)
            return h

        if not root: return 0
        self.Diameter = 0
        dfs(root)
        return self.Diameter
```

```python
class TreeDiameter:

  def __init__(self):
    self.Diameter = 0

  def find_diameter(self, root):
    self.h(root)
    return self.Diameter

  def h(self, node):
    if node is None: return 0

    lh = self.h(node.left)
    rh = self.h(node.right)

    # diameter at the current node will be equal to
    # the height of left subtree + the height of right sub-trees + '1' for the current node
    diameter = lh + rh + 1

    # update the global tree diameter
    self.Diameter = max(self.Diameter, diameter)

    # height of the current node will be equal to
    # the maximum of the height of left or right subtrees plus '1' for the current node
    return max(lh, rh) + 1
```