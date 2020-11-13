nearly identical to LC 0314 except you do sort across the level

- think in BFS but adapted to cols
- use a dict at the levels and another dict for the final results where the key is the col
- remember to keep both dicts sorted by col key to get the correct order
- sort by node val in the same col, then sort by the cols

---

```python
from queue import Queue

class Solution:
    def verticalTraversal(self, root: TreeNode) -> List[List[int]]:
        if not root: return 
        levels = defaultdict(list)
        Q = Queue()
        Q.put((root, 0))
        while not Q.empty():
            new_level = defaultdict(list)
            for _ in range(Q.qsize()):
                node, col = Q.get()
                new_level[col].append(node.val)
                if node.left:
                    Q.put((node.left, col-1))
                if node.right:
                    Q.put((node.right, col+1))
            for col in new_level:
                levels[col] += sorted(new_level[col]) # sort so if two nodes have same col, smaller value comes first
        return [levels[col] for col in sorted(levels)] # sort so they print left to right by col instead of level order
```

The difference is the way of handling nodes that have same x and y coordinates.

LC 314 `If two nodes are in the same row and column, the order should be from left to right.`
When two nodes are in the same position, the order is decided by their x coordinates (node from the left subtree comes first). node6 -> node3

![](https://assets.leetcode.com/users/images/7566ee36-6772-4a65-91d4-17dddec21fe6_1596994995.9065676.png)

LC 987 `If two nodes have the same position, then the value of the node that is reported first is the value that is smaller.`
When two nodes are in the same position, the order is decided by their values (node with smaller value comes first). node3 -> node6
image