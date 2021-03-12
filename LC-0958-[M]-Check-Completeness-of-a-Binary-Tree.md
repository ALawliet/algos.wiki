BFS

```
4 nodes in a row, depth 3 = pos 0,1,2,3
8 nodes in a row, depth 4 = pos 0,1,2,3,4,5,6,7

left (depth, pos) -> (depth + 1, pos * 2)
right (depth, pos) -> (depth + 1, pos * 2 + 1)

completeness = left-justified -> last node position is equal to len of nodes
```

```python
class Solution:
    def isCompleteTree(self, root: TreeNode) -> bool:
        nodes = [(root, 1)] # pos = x, +1 for quick maths
        y = 0
        
        while y < len(nodes):
            node, x = nodes[y]
            y += 1
            if node:
                nodes.append((node.left, 2*x))
                nodes.append((node.right, 2*x+1))
                
        return nodes[-1][1] == len(nodes)
```