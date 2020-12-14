```python
"""
# Definition for a Node.
class Node:
    def __init__(self, val=None, next=None):
        self.val = val
        self.next = next
"""

class Solution:
    def insert(self, head: 'Node', insertVal: int) -> 'Node':
        ins = Node(insertVal, head)
        
        if not head: # edge case point to itself if empty
            ins.next = ins
            return ins
        
        cur = head
        
        while True:
            # insert at end
            if cur.val <= insertVal <= cur.next.val:
                break
            # insert at middle
            elif cur.val > cur.next.val and (insertVal >= cur.val or insertVal <= cur.next.val):
                break
            # insert at head, edge case if all same
            elif cur.next is head:
                break        
            cur = cur.next
            
        ins.next = cur.next
        cur.next = ins
        
        return head
```