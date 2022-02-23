we can't use BFS because it tries to find the optimal/shortest path and we want to make sure we cover all edges at least once

```python
class Solution:
    def findItinerary(self, tickets: List[List[str]]) -> List[str]:
        adj = { src : [] for src, dst in tickets }
        
        tickets.sort() # sort based on the pair
        
        for src, dst in tickets:
            adj[src].append(dst)
            
        res = ['JFK']
        def dfs(src):
            # edges + 1 (JFK)
            if len(res) == len(tickets) + 1:
                return True
            
            # no outgoing edges
            if src not in adj:
                return False
            
            temp = list(adj[src])
            for i, v in enumerate(temp):
                adj[src].pop(i)
                res.append(v)
                
                if dfs(v): return True
                
                # backtrack O((V+E)^2) = O(E^2)
                adj[src].insert(i, v)
                res.pop()
            return False
        
        dfs('JFK')
        return res
```