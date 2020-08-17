```python
class Node:
    def __init__(self, k, v):
        self.key = k
        self.val = v
        self.prev = None
        self.next = None

class LRUCache:
    def __init__(self, capacity):
        self.capacity = capacity
        self.dic = dict()
        # build dummy nodes and connect
        self.head = Node(0, 0)
        self.tail = Node(0, 0)
        self.head.next = self.tail
        self.tail.prev = self.head

    def get(self, key): # check dict, get, refresh, return
        if key in self.dic:
            got_node = self.dic[key]
            
            # refresh this node to the most recent at LL tail
            self._remove(got_node)
            self._add(got_node)
            
            return got_node.val
        
        return -1

    def put(self, key, value): # check dict, remove stale, add new
        # remove stale key first from dict
        if key in self.dic:
            self._remove(self.dic[key])
            
        # add it to LL with dict
        new_node = Node(key, value)
        self._add(new_node) 

    def _remove(self, node):
        p = node.prev
        n = node.next
        p.next = n
        n.prev = p
        
        self.dic.pop(node.key, None)

    def _add(self, node):
        p = self.tail.prev
        p.next = node
        self.tail.prev = node
        node.prev = p
        node.next = self.tail
        
        self.dic[node.key] = node
        
        # remove LL oldest node (after head) if out of capacity to sync with dict
        if len(self.dic) > self.capacity:
            oldest_node = self.head.next
            self._remove(oldest_node)



# Your LRUCache object will be instantiated and called as such:
# obj = LRUCache(capacity)
# param_1 = obj.get(key)
# obj.put(key,value)
```