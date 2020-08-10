```python
class Solution:
    def merge(self, nums1: List[int], m: int, nums2: List[int], n: int) -> None:
        """
        Do not return anything, modify nums1 in-place instead.
        """
        while m > 0 and n > 0:
            k = m+n-1
            if nums1[m-1] >= nums2[n-1]:
                nums1[k] = nums1[m-1]
                m -= 1
            else:
                nums1[k] = nums2[n-1]
                n -= 1
                
        # while loop terminated for nums1 when m <= 0, but nums2 still remains, we know those numbers are the lowest
        if n > 0: nums1[:n] = nums2[:n]
```