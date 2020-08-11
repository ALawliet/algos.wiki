- think in BFS but adapted to cols
- use a dict at the levels and another dict for the final results where the key is the col
- remember to keep both dicts sorted by col key to get the correct order

```python
from queue import Queue

class Solution:
    def verticalTraversal(self, root: TreeNode) -> List[List[int]]:
        if not root: return 
        levels = collections.defaultdict(list)
        Q = Queue()
        Q.put((root, 0))
        while not Q.empty():
            new_level = collections.defaultdict(list)
            for _ in range(Q.qsize()):
                node, col = Q.get()
                new_level[col].append(node.val)
                if node.left:
                    Q.put((node.left, col-1))
                if node.right:
                    Q.put((node.right, col+1))
            for col in new_level:
                levels[col] += sorted(new_level[col]) # sort so if two nodes have same col, smaller one comes first
        return [levels[col] for col in sorted(levels)] # sort so they print left to right by col instead of level order
```