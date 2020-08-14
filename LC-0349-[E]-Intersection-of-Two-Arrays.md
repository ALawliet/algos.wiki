usually they'll give you a version where you assume it's already sorted then expect you to do it in O(n) time and O(1) space (not including the resulting array), so two pointers

```python
class Solution:
    def intersection(self, nums1: List[int], nums2: List[int]) -> List[int]:
        res = [] # assume don't count this space
        i = j = 0
        nums1.sort() # assume sorted
        nums2.sort()
        while i < len(nums1) and j < len(nums2):
            if nums1[i] == nums2[j]:
                if not res or nums1[i] != res[-1]:
                    res.append(nums1[i])
                i += 1
                j += 1
            elif nums1[i] < nums2[j]:
                i += 1
            else:
                j += 1
        return res
```