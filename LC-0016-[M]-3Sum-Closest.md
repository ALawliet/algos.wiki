```python
class Solution:
    def threeSumClosest(self, arr: List[int], target_sum: int) -> int:
      arr.sort()
      smallest_difference = math.inf
      n = len(arr)
      for i in range(n-2):
        l, r = i + 1, n - 1
        while l < r:
          target_diff = target_sum - arr[i] - arr[l] - arr[r]
          if target_diff == 0:  # we've found a triplet with an exact sum
            return target_sum - target_diff  # return sum of all the numbers

          # the second part of the following 'if' is to handle the smallest sum when we have more than one solution
          if abs(target_diff) < abs(smallest_difference) or \
            (abs(target_diff) == abs(smallest_difference) and target_diff > smallest_difference):
            smallest_difference = target_diff  # save the closest and the biggest difference

          if target_diff > 0:
            l += 1  # we need a triplet with a bigger sum
          elif target_diff < 0:
            r -= 1  # we need a triplet with a smaller sum

      return target_sum - smallest_difference
```