use a hashmap of node to clone which also keeps track of visited

```python
"""
# Definition for a Node.
class Node:
    def __init__(self, val = 0, neighbors = None):
        self.val = val
        self.neighbors = neighbors if neighbors is not None else []
"""
from queue import Queue

class Solution:
    def cloneGraph(self, node: 'Node') -> 'Node':
        if not node: return node

        # Dictionary to save the visited node and it's respective clone
        # as key and value respectively. This helps to avoid cycles.
        visited = {} # node => clone

        # Put the first node in the queue
        Q = Queue()
        Q.put(node)
        # Clone the node and put it in the visited dictionary.
        visited[node] = Node(node.val, [])

        # Start BFS traversal
        while not Q.empty():
            # Pop a node say "n" from the from the front of the queue.
            parent = Q.get()
            # Iterate through all the neighbors of the node
            for child in parent.neighbors:
                if child not in visited:
                    # Clone the neighbor and put in the visited, if not present already
                    visited[child] = Node(child.val, [])
                    # Add the newly encountered node to the queue.
                    Q.put(child)
                # Add the clone of the neighbor to the neighbors of the clone node "n".
                visited[parent].neighbors.append(visited[child])

        # Return the clone of the node from visited.
        return visited[node]
```