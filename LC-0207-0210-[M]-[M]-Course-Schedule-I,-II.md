we want all nodes going from left to right, assuming there is no cycle

topsort to collect all nodes in increasing departure time order in linear time with Kahn's indegree

```python
class Solution:
    def canFinish(self, numCourses: int, prerequisites: List[List[int]]) -> bool:
        toposort = []

        G     = {i: [] for i in range(numCourses)}
        indeg = {i: 0  for i in range(numCourses)}

        for edge in prerequisites:
            parent, child = edge[0], edge[1]
            G[parent].append(child)
            indeg[child] += 1

        Q = deque()
        for key in indeg:
            if indeg[key] == 0:
                Q.append(key)

        while Q:
            node = Q.popleft()
            toposort.append(node)
            for neighbor in G[node]:
                indeg[neighbor] -= 1
                if indeg[neighbor] == 0:
                    Q.append(neighbor)
                    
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
        G = [[] for i in range(numCourses)]
        visit = [UNVISITED for i in range(numCourses)]
        
        for edge in prerequisites:
            parent, child = edge[0], edge[1]
            G[parent].append(child)
            
        def dfs(i):
            if visit[i] == VISITING: return False
            if visit[i] == VISITED: return True # not needed but speeds up

            visit[i] = VISITING
            for neighbor in G[i]:
                if dfs(neighbor) == False:
                    return False
            visit[i] = VISITED

            return True
        
        for v in range(numCourses):
            if dfs(v) == False:
                return False
        return True
```

---

II: just don't forget to reverse the result

```python
class Solution:
    def findOrder(self, numCourses: int, prerequisites: List[List[int]]) -> List[int]:
        toposort = []

        G     = {i: [] for i in range(numCourses)}
        indeg = {i: 0  for i in range(numCourses)}

        for edge in prerequisites:
            parent, child = edge[0], edge[1]
            G[parent].append(child)
            indeg[child] += 1

        Q = deque()
        for key in indeg:
            if indeg[key] == 0:
                Q.append(key)

        while Q:
            node = Q.popleft()
            toposort.append(node)
            for neighbor in G[node]:
                indeg[neighbor] -= 1
                if indeg[neighbor] == 0:
                    Q.append(neighbor)
                    
        return reversed(toposort) if len(toposort) == numCourses else []
```