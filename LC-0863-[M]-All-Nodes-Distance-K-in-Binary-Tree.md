```python
class Solution:
    def distanceK(self, root: TreeNode, target: TreeNode, K: int) -> List[int]:
        res = []

        adj = defaultdict(list)
        visited = set()
        Q = deque()

        # convert tree (directed acyclic graph) to undirected graph adj list
        # to do this we need to know the parent
        def dfs(node, parent):
            if not node:
                return

            if parent:
                adj[node].append(parent)

            if node.left:
                adj[node].append(node.left)
                dfs(node.left, node)

            if node.right:
                adj[node].append(node.right)
                dfs(node.right, node)
        
        dfs(root, None)
        
        # now we have a graph, now we can use simply BFS to calculate K distance from node
        Q.append((target, 0))
        
        while Q:
            node, distance = Q.popleft()
            visited.add(node)
            
            if distance == K:
                res.append(node.val)
            
            # adjacency list traversal
            for neighbor in adj[node]:
                if neighbor not in visited:
                    Q.append((neighbor, distance + 1)) 
                
        return res
```

```python
class Solution2:
    def distanceK(self, root: TreeNode, target: TreeNode, K: int) -> List[int]:
        ans = []

        # Return distance from node to target if exists, else -1
        # Vertex distance: the # of vertices on the path from node to target
        def dfs(node):
            if not node:
                return -1
            elif node is target:
                subtree_add(node, 0)
                return 1
            else:
                L = dfs(node.left)
                R = dfs(node.right)
                if L != -1:
                    if L == K: ans.append(node.val)
                    subtree_add(node.right, L + 1)
                    return L + 1
                elif R != -1:
                    if R == K: ans.append(node.val)
                    subtree_add(node.left, R + 1)
                    return R + 1
                else:
                    return -1

        # Add all nodes 'K - dist' from the node to answer.
        def subtree_add(node, dist):
            if not node:
                return
            elif dist == K:
                ans.append(node.val)
            else:
                subtree_add(node.left, dist + 1)
                subtree_add(node.right, dist + 1)

        dfs(root)
        return ans
```
        
        
