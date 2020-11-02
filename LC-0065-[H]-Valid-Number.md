DFA = deterministic finite automaton
![](https://normanyahq.github.io/static/files/valid_number_dfa.svg)

```python
class Solution(object):
  def isNumber(self, s):
      """
      :type s: str
      :rtype: bool
      """
      #define a DFA
      state = [{}, 
              {'blank': 1, 'sign': 2, 'digit':3, '.':4}, #q1
              {'digit':3, '.':4}, #q2
              {'digit':3, '.':5, 'e':6, 'blank':9}, #q3
              {'digit':5}, #q4
              {'digit':5, 'e':6, 'blank':9}, #q5
              {'sign':7, 'digit':8}, #q6
              {'digit':8}, #q7
              {'digit':8, 'blank':9}, #q8
              {'blank':9}] #q9
      q = 1 # current state
      for c in s:
          if c >= '0' and c <= '9':
              c = 'digit'
          if c == ' ':
              c = 'blank'
          if c in ['+', '-']:
              c = 'sign'
          if c not in state[q].keys():
              return False
          q = state[q][c]
      if q not in [3,5,8,9]:
          return False
      return True
```