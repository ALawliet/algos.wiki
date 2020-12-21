we want all nodes going from left to right, assuming there is no cycle

topsort to collect all nodes in increasing departure time order in linear time

or Kahn's indegree

can also do DFS on a directed graph to detect a cycle

```python
from queue import Queue

class Solution:
    def canFinish(self, numCourses: int, prerequisites: List[List[int]]) -> bool:
        toposort = []

        G     = {i: [] for i in range(numCourses)}
        indeg = {i: 0  for i in range(numCourses)}

        for edge in prerequisites:
            parent, child = edge[0], edge[1]
            G[parent].append(child)
            indeg[child] += 1

        Q = Queue()
        for key in indeg:
            if indeg[key] == 0:
                Q.put(key)

        while not Q.empty():
            node = Q.get()
            toposort.append(node)
            for neighbor in G[node]:
                indeg[neighbor] -= 1
                if indeg[neighbor] == 0:
                    Q.put(neighbor)
                    
        return len(toposort) == numCourses
        # if len(toposort) != numCourses: return False # was only able to partial topo sort because there was a cycle
```