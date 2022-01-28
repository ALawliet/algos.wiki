- combine the lengths and do it backwards to save space
- if one is done early, copy that shorter one over into the longer one

---

```python
class Solution:
    def merge(self, A: List[int], a: int, B: List[int], b: int) -> None:
        """
        Do not return anything, modify nums1 in-place instead.
        """
        while a > 0 and b > 0:
            c = a + b - 1
            if A[a-1] >= B[b-1]:
                A[c] = A[a-1]
                a -= 1
            else:
                A[c] = B[b-1]
                b -= 1
                
        # while loop done early for A but B still remains, copy remaining into other
        A[:a] = B[:b]
```