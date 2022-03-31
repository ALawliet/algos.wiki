```python
class Solution:
    def calcEquation(self, equations: List[List[str]], values: List[float], queries: List[List[str]]) -> List[float]:
        # build graph
        G = defaultdict(dict)
        for (a, b), v in zip(equations, values):
            G[a][b] = v
            G[b][a] = 1/v
            
        visited = set()
        def dfs(a, b):
            if a in visited:
                return -1
            
            if b in G[a]:
                return G[a][b]
            
            visited.add(a)
            res = -1
            for neighbor in G[a]:
                res = dfs(neighbor, b)
                if res != -1:
                    res *= G[a][neighbor]
                    break
                    
            visited.remove(a) # backtrack
            return res
        
        return [dfs(a, b) for a, b in queries]
```