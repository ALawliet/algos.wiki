![](https://raw.githubusercontent.com/hot13399/leetcode-graphic-answer/master/138.%20Copy%20List%20with%20Random%20Pointer.jpg)

```python
T: O(n)
S: O(1)
"""
# Definition for a Node.
class Node:
    def __init__(self, x: int, next: 'Node' = None, random: 'Node' = None):
        self.val = int(x)
        self.next = next
        self.random = random
"""

class Solution:
    def copyRandomList(self, head: 'Optional[Node]') -> 'Optional[Node]':
        if not head: return head

        # 1) make a ' copy next to each original
        c = head
        while c:
            oldnext = c.next # temp
            c.next = Node(c.val)
            c.next.next = oldnext
            c = oldnext
        
        # 2) assign the random pointers for the copies using the originals
        c = head
        while c:
            if c.random: # original has random
                c.next.random = c.random.next # copy random = original random copy
            c = c.next.next
            
        # 3) split off the copy

        # c = head
        copyHead = head.next
        _c = copyHead
        while _c.next: # we're starting at the 2nd and want to go 1 past the last so check .next
            # c.next = c.next.next
            # c = c.next
            
            _c.next = copy.next.next
            _c = _c.next
        # c.next = c.next.next
        
        return copyHead
```

```python
T: O(n)
S: O(n)
"""
# Definition for a Node.
class Node:
    def __init__(self, x: int, next: 'Node' = None, random: 'Node' = None):
        self.val = int(x)
        self.next = next
        self.random = random
"""

class Solution:
    # @param head, a RandomListNode
    # @return a RandomListNode
    def copyRandomList(self, head):
        dic = collections.defaultdict(lambda: Node(0))
        dic[None] = None
        n = head
        while n:
            dic[n].val = n.val
            dic[n].next = dic[n.next]
            dic[n].random = dic[n.random]
            n = n.next
        return dic[head]
```