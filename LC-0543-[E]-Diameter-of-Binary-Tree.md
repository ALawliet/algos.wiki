- inverted-V where the final diameter is the max of the / and \ paths
- global problem: max diameter
- local problem: max height

```python
class Solution:
    def diameterOfBinaryTree(self, root: TreeNode) -> int:
        if not root: return 0
        self.diameter = 0
        
        def dfs(node):
            if not node.left and not node.right: return 0
            
            LH = RH = 0
            diameter = 0
            if node.left:
                LH = dfs(node.left)
                diameter += LH + 1
            if node.right:
                RH = dfs(node.right)
                diameter += RH + 1
                
            height = max(LH, RH) + 1
            self.diameter = max(self.diameter, diameter)
            return height
        
        dfs(root)
        return self.diameter
```

```python
class TreeDiameter:

  def __init__(self):
    self.treeDiameter = 0

  def find_diameter(self, root):
    self.calculate_height(root)
    return self.treeDiameter

  def calculate_height(self, node):
    if node is None:
      return 0

    L = self.calculate_height(node.left)
    R = self.calculate_height(node.right)

    # diameter at the current node will be equal to the height of left subtree +
    # the height of right sub-trees + '1' for the current node
    diameter = L + R + 1

    # update the global tree diameter
    self.treeDiameter = max(self.treeDiameter, diameter)

    # height of the current node will be equal to the maximum of the hights of
    # left or right subtrees plus '1' for the current node
    return max(L, R) + 1
```