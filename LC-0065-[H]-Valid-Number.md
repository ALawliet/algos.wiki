We use three flags: met_dot, met_e, met_digit, mark if we have met ., e or any digit so far. First we strip the string, then go through each char and make sure:

- If char == + or char == -, then prev char (if there is) must be e
- . cannot appear twice or after e
- e cannot appear twice, and there must be at least one digit before and after e
- All other non-digit char is invalid
---

```python
class Solution(object):
    def isNumber(self, s):
        """
        :type s: str
        :rtype: bool
        """
        s = s.strip()
        met_dot = met_e = met_digit = False
        for i, char in enumerate(s):
            if char in ['+', '-']:
                if i > 0 and s[i-1] != 'e':
                    return False
            elif char == '.':
                if met_dot or met_e:
                    return False
                met_dot = True
            elif char == 'e':
                if met_e or not met_digit:
                    return False
                met_e, met_digit = True, False
            elif char.isdigit():
                met_digit = True
            else:
                return False
        return met_digit
```

---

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
          if '0' <= c <= '9':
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