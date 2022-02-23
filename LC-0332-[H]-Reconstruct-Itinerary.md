we can't use BFS because it tries to find the optimal/shortest path and we want to make sure we cover all edges at least once

intuitive O(E^2)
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

optimized Euler Path

(adds in order of no more edges then backtracks so we need to reverse the sort order and then the result order)

recursive
```python
def findItinerary(self, tickets):
    targets = defaultdict(list)

    for a, b in sorted(tickets)[::-1]:
        targets[a].append(b)

    route = []

    def visit(airport):
        while targets[airport]:
            visit(targets[airport].pop())
        route.append(airport)

    visit('JFK')

    return route[::-1]
```

iterative
```python
def findItinerary(self, tickets):
    targets = defaultdict(list)

    for a, b in sorted(tickets)[::-1]:
        targets[a].append(b)

    route = []
    S = ['JFK']

    while S:
        while targets[S[-1]]: # has neighbors, traverse them
            S.append(targets[S[-1]].pop()) # grab the last neighbor (first lexico after sorting)
        route.append(S.pop()) # no more edges, add to result

    return route[::-1]
```