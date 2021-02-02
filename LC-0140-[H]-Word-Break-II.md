https://www.youtube.com/watch?v=uR3RElKnrkU&ab_channel=anotherdigitalnomad

```
pine -> ...
pine -> apple -> ...
pine -> apple -> pen -> ...
pine -> apple -> pen -> apple -> ... ''

pine -> applepen -> ...
pine -> applepen -> apple -> ...

pineapple -> ...
pineapple -> pen -> ...
pineapple -> pen -> apple -> ... ''
```

```python
class Solution:
    def wordBreak(self, s: str, wordDict: List[str]) -> List[str]:
        memo_s_to_res = {}
        
        def dp(s):
            if s in memo_s_to_res:
                return memo_s_to_res[s]
            
            res = []
            # base case
            if not s:
                res.append('')
                return res
            
            # break str apart and append the substrings to the first word(s)
            else:
                for word in wordDict:
                    if s.startswith(word):
                        substrings = dp(s[len(word):]) # subsets
                        for substring in substrings:
                            optional_space = '' if not substring else ' '
                            res.append(word + optional_space + substring)
    
            memo_s_to_res[s] = res
            return res
            
        return dp(s)
```