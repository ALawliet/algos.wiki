```python
class Solution:
    def longestOnes(self, A: List[int], K: int) -> int:
        max_len = 0
        max_repeat = 0

        l = 0
        for r in range(len(A)):
            if A[r] == 1:
                max_repeat += 1

            if (r - l + 1) - max_repeat > K:
                if A[l] == 1:
                    max_repeat -= 1

                l += 1

            max_len = max(max_len, r - l + 1)

        return max_len
```