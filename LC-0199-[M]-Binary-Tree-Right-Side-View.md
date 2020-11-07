level-order traversal BFS and just append the rightmost [-1] node at each level

---

```python
class Solution:
    def rightSideView(self, root: TreeNode) -> List[int]:
        if not root: return []
        res = []
        
        Q = deque([root])
        while Q:
            w = len(Q)
            
            for _ in range(w):
                node = Q.popleft()
                
                level = []
                level += node.val,
                
                if node.left:
                    Q += node.left,
                if node.right:
                    Q += node.right,
                    
            res += level[-1],
            
        return res
```