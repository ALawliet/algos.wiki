https://www.youtube.com/watch?v=uR3RElKnrkU&ab_channel=anotherdigitalnomad

```
pine -> (all other substrs)
pine -> apple -> (all other substrs)
pine -> apple -> pen -> (all other substrs)
pine -> apple -> pen -> apple -> (all other substrs) ''

pine -> applepen -> (all other substrs)
pine -> applepen -> apple -> (all other substrs) ''

pineapple -> (all other substrs)
pineapple -> pen -> (all other substrs)
pineapple -> pen -> apple -> (all other substrs) ''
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
                        substrings = dp(s[len(word):])
                        for substring in substrings:
                            optional_space = '' if not substring else ' '
                            res.append(word + optional_space + substring)
    
            memo_s_to_res[s] = res
            return res
            
        return dp(s)
```