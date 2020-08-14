```python
case 1: outside left: x - A[mid] < A[mid + k] - x, need to move window go left
-------(x)----A[mid]-----------------A[mid + k]----------

case 2: inside left is smaller: x - A[mid] < A[mid + k] - x, need to move window go left again
-------A[mid]----(x)-----------------A[mid + k]----------

case 3: inside left is larger: x - A[mid] > A[mid + k] - x, need to move window go right
-------A[mid]------------------(x)---A[mid + k]----------

case 4: outside right: x - A[mid] > A[mid + k] - x, need to move window go right
-------A[mid]---------------------A[mid + k]----(x)------
```

```python
class Solution:
    def findClosestElements(self, A: List[int], k: int, x: int) -> List[int]:
        l, r = 0, len(A) - k
        while l < r:
            m = (l + r) // 2
            dist_x_to_l = x - A[m]
            dist_r_to_x = A[m + k] - x
            if dist_x_to_l > dist_r_to_x:
                l = m + 1
            else:
                r = m
        return A[l:l + k]
```