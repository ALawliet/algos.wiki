```python
class Solution:
    def removeElements(self, head: ListNode, val: int) -> ListNode:
        dum = ListNode(-1)
        dum.next = head
        
        prev = dum
        cur = head
        while cur:
            if cur.val == val:
                prev.next = cur.next # skip over it
            else:
                prev = cur
            cur = cur.next
        
        return dum.next
```