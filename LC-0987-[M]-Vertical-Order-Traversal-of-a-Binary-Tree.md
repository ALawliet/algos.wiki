nearly identical to LC 0314 except you do sort across the level
The difference is the way of handling nodes that have same x and y coordinates.

- think in BFS but adapted to cols
- use a dict at levels `col=>[val]` and another dict `col=>[levels of vals]`
- sort by node val in same col, then sort by col order instead of level-order

---

```python
class Solution:
    def verticalTraversal(self, root: TreeNode) -> List[List[int]]:
        if not root: return 
        
        levels = defaultdict(list)
        
        Q = deque([(root, 0)])
        while Q:
            level = defaultdict(list)
            for _ in range(len(Q)):
                node, col = Q.popleft()
                level[col] += node.val,
                if node.left:
                    Q += (node.left, col-1),
                if node.right:
                    Q += (node.right, col+1),
                    
            for col in level:
                levels[col] += sorted(level[col]) # sort so if two nodes have same col, smaller value comes first
                
        return [levels[col] for col in sorted(levels)] # sort so they print left to right by col key instead of level-order
```





LC 987 `If two nodes have the same position, then the value of the node that is reported first is the value that is smaller.`
When two nodes are in the same position, the order is decided by their values (node with smaller value comes first). node3 -> node6
image


```python
class Solution:
    def verticalTraversal(self, root: TreeNode) -> List[List[int]]:
        if not root: return 
        
        levels = defaultdict(list)
        
        Q = deque([(root, 0)])
        while Q:
            level = defaultdict(list)
            for _ in range(len(Q)):
                node, col = Q.popleft()
                level[col] += node.val,
                if node.left:
                    Q += (node.left, col-1),
                if node.right:
                    Q += (node.right, col+1),
                    
            for col in level:
                levels[col] += level[col] # sort so if two nodes have same col, just go left to right
                
        return [levels[col] for col in sorted(levels)] # sort so they print left to right by col key instead of level-order
```





