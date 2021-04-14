we want all nodes going from left to right, assuming there is no cycle

topsort to collect all nodes in increasing departure time order in linear time with Kahn's indegree

pay attention to the ordering e.g. [0,1] means you gotta take course 1 before course 0 so you either build indegrees with 0<-1 (a<-b) and reverse the toposort at the end or do 1->0 (b->a)

```python
class Solution:
    def canFinish(self, numCourses: int, prerequisites: List[List[int]]) -> bool:
        toposort = []

        adj   = {i: [] for i in range(numCourses)}
        indeg = {i: 0 for i in range(numCourses)}
        
        for u, v in prerequisites:
            adj[u].append(v)
            indeg[v] += 1
            
        Q = deque([i for i in indeg if indeg[i] == 0])
        
        while Q:
            u = Q.popleft()
            toposort.append(u)
            for v in adj[u]:
                indeg[v] -= 1
                if indeg[v] == 0: Q.append(v)
                    
        return len(toposort) == numCourses

        # if len(toposort) != numCourses: return False # was only able to partial topo sort because there was a cycle
```

can also do DFS on a directed graph to detect a cycle

in a DAG, if we re-visit (VISITING = -1 = gray) the SAME VERTEX on the SAME PATH (it's ok if they're on different paths) then this is a cycle
```python
UNVISITED = 0 # white
VISITING = -1 # gray
VISITED = 1 # black

class Solution:
    def canFinish(self, numCourses, prerequisites):
        adj   = {i: [] for i in range(numCourses)}
        visit = {i: UNVISITED for i in range(numCourses)}
        
        for u, v in prerequisites:
            adj[u].append(v)
            
        def dfs(u):
            if visit[u] == VISITING: return False
            if visit[u] == VISITED: return True # not needed but speeds up

            visit[u] = VISITING
            for v in adj[u]:
                if dfs(v) == False:
                    return False
            visit[u] = VISITED

            return True
        
        for u in range(numCourses):
            if dfs(u) == False:
                return False
        return True
```

---

II

```python
class Solution:
    def findOrder(self, numCourses: int, prerequisites: List[List[int]]) -> List[int]:
        toposort = []

        adj   = {i: [] for i in range(numCourses)}
        indeg = {i: 0 for i in range(numCourses)}
        
        for u, v in prerequisites:
            adj[u].append(v)
            indeg[v] += 1
            
        Q = deque([i for i in indeg if indeg[i] == 0])
        
        while Q:
            u = Q.popleft()
            toposort.append(u)
            for v in adj[u]:
                indeg[v] -= 1
                if indeg[v] == 0: Q.append(v)
                    
        return reversed(toposort) if len(toposort) == numCourses else []
```

```python
class Solution:
    def findOrder(self, numCourses: int, prerequisites: List[List[int]]) -> List[int]:
        toposort = []

        adj   = {i: [] for i in range(numCourses)}
        indeg = {i: 0 for i in range(numCourses)}
        
        for a, b in prerequisites:
            adj[b].append(a)
            indeg[a] += 1
            
        Q = deque([i for i in indeg if indeg[i] == 0])
        
        while Q:
            u = Q.popleft()
            toposort.append(u)
            for v in adj[u]:
                indeg[v] -= 1
                if indeg[v] == 0: Q.append(v)
                    
        return toposort if len(toposort) == numCourses else []
```