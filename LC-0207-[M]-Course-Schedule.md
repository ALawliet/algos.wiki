we want all nodes going from left to right, assuming there is no cycle

topsort to collect all nodes in increasing departure time order in linear time

or Kahn's indegree

can also do DFS on a directed graph to detect a cycle

```python
from queue import Queue

class Solution:
    def canFinish(self, numCourses: int, prerequisites: List[List[int]]) -> bool:
        top_sort = []

        indeg = {i: 0  for i in range(numCourses)}
        G     = {i: [] for i in range(numCourses)}

        for edge in prerequisites:
            node, neighbor = edge[0], edge[1]
            G[node].append(neighbor)
            indeg[neighbor] += 1

        Q = Queue()
        for key in indeg:
            if indeg[key] == 0:
                Q.put(key)

        while not Q.empty():
            node = Q.get()
            top_sort.append(node)
            for neighbor in G[node]:
                indeg[neighbor] -= 1
                if indeg[neighbor] == 0:
                    Q.put(neighbor)
                    
        return len(top_sort) == numCourses

        # if len(top_sort) != numCourses: return False # was only able to partial top sort
```