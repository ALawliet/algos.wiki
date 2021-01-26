use a hashmap of node to its clone which also keeps track of the visited nodes and just BFS

```python
"""
# Definition for a Node.
class Node:
    def __init__(self, val = 0, neighbors = None):
        self.val = val
        self.neighbors = neighbors if neighbors is not None else []
"""
class Solution:
    def cloneGraph(self, node: 'Node') -> 'Node':
        if not node: return node

        Q = deque([node])

        visited_to_clone = {node: Node(node.val, [])} # visited node => clone

        while Q:
            parent = Q.popleft()

            for child in parent.neighbors:
                if child not in visited_to_clone:
                    visited_to_clone[child] = Node(child.val, [])
                    Q.append(child)

                visited_to_clone[parent].neighbors.append(visited_to_clone[child])

        # Return the clone of the node from visited.
        return visited_to_clone[node]
```

```python
"""
# Definition for a Node.
class Node:
    def __init__(self, val = 0, neighbors = None):
        self.val = val
        self.neighbors = neighbors if neighbors is not None else []
"""
class Solution:
    def cloneGraph(self, node: 'Node') -> 'Node':
        if not node: return node

        # Dictionary to save the visited node and it's respective clone
        # as key and value respectively. This helps to avoid cycles.
        visited_to_clone = {} # visited node => clone

        # Put the first node in the queue
        Q = deque([node])
        # Clone the node and put it in the visited dictionary.
        visited_to_clone[node] = Node(node.val, [])

        # Start BFS traversal
        while Q:
            # Pop a node say "n" from the from the front of the queue.
            parent = Q.popleft()

            # Iterate through all the neighbors of the node
            for child in parent.neighbors:
                if child not in visited_to_clone:
                    # Clone the neighbor and put in the visited, if not present already
                    visited_to_clone[child] = Node(child.val, [])
                    # Add the newly encountered node to the queue.
                    Q.append(child)

                # Add the clone of the neighbor to the neighbors of the clone node "n".
                visited_to_clone[parent].neighbors.append(visited_to_clone[child])

        # Return the clone of the node from visited.
        return visited_to_clone[node]
```