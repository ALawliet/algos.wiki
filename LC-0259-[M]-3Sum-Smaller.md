```python
class Solution:
    def threeSumSmaller(self, arr: List[int], target: int) -> int:
        arr.sort()
        count = 0
        n = len(arr)
        for i in range(n - (3-1)):
            l, r = i + 1, n - 1
            target_sum = target - arr[i]
            while l < r:
                if arr[l] + arr[r] < target_sum:
                    count += r - l
                    l += 1
                else:
                    r -= 1
        return count
```