```python
class Solution:
    def nextGreaterElement(self, nums1: List[int], nums2: List[int]) -> List[int]:
        next_greater = {}
        stack = []

        for num in nums2:
            while stack and stack[-1] < num:
                prev_num = stack.pop()
                next_greater[prev_num] = num
            stack.append(num)
            
        return [next_greater.get(i, -1) for i in nums1]
```