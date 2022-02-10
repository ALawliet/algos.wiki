https://www.youtube.com/watch?v=XVuQxVej6y8&ab_channel=NeetCode
```python
# Definition for singly-linked list.
# class ListNode:
#     def __init__(self, val=0, next=None):
#         self.val = val
#         self.next = next
class Solution:
    def removeNthFromEnd(self, head: Optional[ListNode], n: int) -> Optional[ListNode]:
        dum = ListNode(-1, head)
        left = dum
        right = head
        
        while n > 0 and right:
            right = right.next
            n -= 1
            
        while right:
            left = left.next
            right = right.next
            
        # delete
        left.next = left.next.next
        # l
        # 1 -> 2 -> 3
        return dum.next
```