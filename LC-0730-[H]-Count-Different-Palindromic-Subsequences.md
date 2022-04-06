```python
class Solution:
    def countPalindromicSubsequences(self, S: str) -> int:
        n = len(S)
        dp = [[1 if j==i else 0 for i in range(n)] for j in range(n)]
        
        for k in range(1, n):
            for i in range(n - k):
                j = i + k
                if S[i] != S[j]:
                    # left + down + diag
                    dp[i][j] = dp[i][j-1] + dp[i+1][j] - dp[i+1][j-1]
                else:
                    # skip dupes
                    l, r = i + 1, j - 1
                    while l <= r and S[l] != S[i]: l += 1
                    while l <= r and S[r] != S[j]: r -= 1
                        
                    # d[box]d
                    dp[i][j] = dp[i+1][j-1] * 2
                    
                    # the more duplicates there are in the box, the less we count it to avoid the duplicates
                    if l > r:
                        dp[i][j] += 2 # box no d (-0)
                    elif l == r: 
                        dp[i][j] += 1 # box 1 d (-1)
                    elif l < r:
                        dp[i][j] -= dp[l+1][r-1] # box at least 2 d (-box)
                        
        return dp[0][n-1] % (10**9 + 7)
```