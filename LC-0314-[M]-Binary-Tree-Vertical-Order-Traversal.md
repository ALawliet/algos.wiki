nearly identical to LC 0987 except you don't sort across the level because you want to print left to right by vertical col instead of across in level order

```python
from queue import Queue

class Solution:
    def verticalOrder(self, root: TreeNode) -> List[List[int]]:
        if not root: return 

        levels = defaultdict(list)

        Q = Queue()
        Q.put((root, 0))
        while not Q.empty():
            new_level = defaultdict(list)

            # loop across level/horizontal/width like len(grid)
            for _ in range(Q.qsize()):
                node, col = Q.get()
                new_level[col].append(node.val)
                if node.left:
                    Q.put((node.left, col-1))
                if node.right:
                    Q.put((node.right, col+1))

            # loop across column/vertical/height of the level like len(grid[0])
            for col in new_level:
                levels[col] += new_level[col] # left to right

        return [levels[col] for col in sorted(levels)] # sort so they print left to right by col instead of level order
```