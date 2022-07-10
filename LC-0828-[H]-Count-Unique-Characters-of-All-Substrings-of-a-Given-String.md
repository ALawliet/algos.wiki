```python
class Solution:
    def uniqueLetterString(self, s: str) -> int:
        freq = [[-1, -1]]*26
        n = len(s)
        dp = [0]*n
        dp[0] = 1
        code0 = ord(s[0]) - ord('A')
        freq[code0] = [-1, 0]
        for i in range(1, n):
            code = ord(s[i]) - ord('A')
            second_last_idx, last_idx = freq[code]
            dp[i] = dp[i - 1] + (i - last_idx) - (last_idx - second_last_idx)
            freq[code] = [last_idx, i]
        return sum(dp)
    
    def uniqueLetterString(self, S: str) -> int:
        res=[0]*(len(S)+1)
        idxs=[[-1,-1]]*26
        for i,c in enumerate(S):
            code=ord(c)-ord('A')
            first,second=idxs[code]
            res[i+1]=1+res[i]+(i-1-second)-(second-first)
            idxs[code]=[second,i]
        return sum(res)%(10**9+7)
    
    def uniqueLetterString(self, S):
        index = {c: [-1, -1] for c in ascii_uppercase}
        res = 0
        for i, c in enumerate(S):
            k, j = index[c]
            res += (i - j) * (j - k)
            index[c] = [j, i]
        for c in index:
            k, j = index[c]
            res += (len(S) - j) * (j - k)
        return res % (10**9 + 7)
    
    def uniqueLetterString(self, s: str) -> int:
        """
        The key ideas behind the solution:
        1. The maximum possible (length?) substrings that can end at an index are i + 1.
        2. The contribution of a character to this substring is (i + 1) - it's last seen position.
        3. At each point, sum of all contributions, gives the number of total substrings found so far.
        4. The last seen position of char is actually i + 1.
        """
        last_position = defaultdict(int) # Used for storing the last position of each character
        contribution = defaultdict(int) # Used for storing the contribution of each character so far. This
        # will possibly be updated throughout the string traversal
        res = 0
        
        for i, char in enumerate(s):
            max_possible_substrs_at_idx = i + 1
            contribution[char] = max_possible_substrs_at_idx - last_position[char]
            
            res+=sum(contribution.values()) # total number of substrings found so far
            last_position[char] = i + 1
            
        return res
```