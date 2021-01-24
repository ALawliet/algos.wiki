```python
class Solution:
    def insert(self, head: 'Node', insertVal: int) -> 'Node':
        ins = Node(insertVal, head)
        
        # empty list
        if not head:
            ins.next = ins
            return ins
        
        cur = head 
        
        while True:
            # insert end, <= AND
            if (cur.val <= cur.next.val) and (cur.val <= insertVal and insertVal <= cur.next.val):
                break

            # insert middle, > OR
            elif (cur.val > cur.next.val) and (cur.val <= insertVal or insertVal <= cur.next.val):
                break
                
            # exhausted
            if cur.next is head:
                break
                
            cur = cur.next
                
        ins.next = cur.next
        cur.next = ins 
        
        return head
```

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
        
        if not head: # edge case empty list just point to itself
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
            # insert at head, edge case if all nodes are the same and we traversed the whole list without meeting the above conds
            elif cur.next is head:
                break        
            cur = cur.next
            
        ins.next = cur.next
        cur.next = ins
        
        return head
```