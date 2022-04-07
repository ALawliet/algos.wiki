understand LC 0209 [M] Minimum Size Subarray Sum first

```python
class Solution:
    def shortestSubarray(self, A: List[int], K: int) -> int:
        n = len(A)
        
        pre_sums = [0]
        
        for i in range(n):
            pre_sums.append(A[i] + pre_sums[-1]) # range sum
            
        # maintain an increasing queue (deque so we can remove the front when we don't need it anymore)
        # such that we pop when we get an increasing sequence then a smaller number
        # because that number at the end of the queue create the biggest difference and is the closest to the current index therefore shortest
        inc_q = deque()
        
        ans = sys.maxsize
        
        for right, s in enumerate(pre_sums):
            while inc_q and s - pre_sums[inc_q[0]] >= K:
                ans = min(ans, right - inc_q.popleft())
                
            while inc_q and s <= pre_sums[inc_q[-1]]:
                inc_q.pop()
                
            inc_q.append(right)
            
        return ans if ans < sys.maxsize else -1
```