```python
class Solution:
    def countComponents(self, n: int, edges: List[List[int]]) -> int:
        G = {v: set() for v in range(n)}
        for v1, v2 in edges:
            G[v1].add(v2) ; G[v2].add(v1)
            
        def dfs(node):
            visited.add(node)
            for neighbor in G[node]:
                if neighbor not in visited:
                    dfs(neighbor)
                    
        visited = set()
        num_components = 0
        for v in range(n):
            if v not in visited:
                num_components += 1
                dfs(v)
        return num_components
```


```python
from queue import Queue

class Solution:
    def countComponents(self, n: int, edges: List[List[int]]) -> int:
        G = {v: set() for v in range(n)}
        for v1, v2 in edges:
            G[v1].add(v2) ; G[v2].add(v1) # undirected: if v1 is connected to v2, then v2 is also connected to v1 (v1<>v2)
        
        visited = set()

        def bfs(v):
            Q = Queue()
            Q.put(v)
            visited.add(v)
            while not Q.empty():
                node = Q.get()
                for neighbor in G[node]:
                    if neighbor not in visited:
                        visited.add(neighbor)
                        Q.put(neighbor)
        
        num_components = 0
        for v in range(n):
            if v not in visited:
                num_components += 1
                bfs(v)
        return num_components
```

same algo as Number of Islands

```python
from queue import Queue

class Solution:
    def countComponents(self, n: int, edges: List[List[int]]) -> int:
        # the edges are not the neighbors but the connections
        # so have to use this info to build the adj map of neighbors
        # python set() is implemented as hashtable with O(1) lookups
        G = {v: set() for v in range(n)}
        for v1, v2 in edges:
            # if v1 is connected to v2, then v2 is also connected to v1
            G[v1].add(v2) ; G[v2].add(v1)
        print(G)
        
        def bfs(v):
            Q = Queue()
            Q.put(v)
            visited.add(v)
            while not Q.empty():
                node = Q.get()
                for neighbor in G[node]:
                    if neighbor not in visited:
                        visited.add(neighbor)
                        Q.put(neighbor)
                        
        def dfs(node):
            visited.add(node)
            for neighbor in G[node]:
                if neighbor not in visited:
                    dfs(neighbor)
                        
        visited = set()
        num_components = 0
        for v in range(n):
            if v not in visited:
                num_components += 1
                bfs(v)
                # dfs(v)
        return num_components
```
```
DFS/BFS can also be used to find connected components, so screw union-find

O(n) implicit + O(m) explicit
where n is the stack/queue push/pop
trees m = n - 1
= O(m+n)
```