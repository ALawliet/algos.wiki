- combine the lengths and do it backwards to save space
- if one is done early, copy it over into the longer one

---

```python
class Solution:
    def merge(self, A: List[int], m: int, B: List[int], n: int) -> None:
        """
        Do not return anything, modify nums1 in-place instead.
        """
        while m > 0 and n > 0:
            k = m + n - 1
            if A[m-1] >= B[n-1]:
                A[k] = A[m-1]
                m -= 1
            else:
                A[k] = B[n-1]
                n -= 1
                
        # while loop done early for A but B still remains, copy remaining into other
        A[:n] = B[:n]
```