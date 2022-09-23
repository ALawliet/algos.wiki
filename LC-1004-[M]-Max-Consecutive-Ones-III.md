consecutive => sliding window

you can flip at most k 0's

```python
class Solution:
    def longestOnes(self, A: List[int], k: int) -> int:
        max_len = 0
        consecutive = 0

        l = 0
        for r in range(len(A)):
            if A[r] == 1:
                consecutive += 1

            if (r - l + 1) - consecutive > k:
                if A[l] == 1:
                    consecutive -= 1
                l += 1

            max_len = max(max_len, r - l + 1)

        return max_len
```