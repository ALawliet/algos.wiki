- num = num*10 + int(s[i]) to handle tenths place
- for addition/subtraction, just loop and add/subtract
- for multiplication and division, use a stack to get the previous value
- for parens () grouped expressions, use recursion while tracking the end pointer

---

int division should truncate (NOT floor) towards 0: use int() or math.trunc() (`//` breaks with negative numbers)
```
>>> -3/2
-1.5
>>> int(-3/2)
-1
>>> -3//2
-2
>>> math.trunc(-3/2)
-1
```

vocab:
- operator: +, -, *, /
- operand: number value being operated on

## II
```python
'''
the correct answer of -3/2 is -1 because we want to truncate the negative answer towards 0 (round up) with int(x/y) or math.trunc(x/y)
if it were 3/2 it would be 1 because we want to truncate the postive answer towards 0 (round down)
>>> -3/2
-1.5
>>> -3//2
-2
>>> int(-3/2)
-1
>>> int(3//2)
1
>>> int(-3//2)
-2
>>> math.trunc(-3/2)
-1
'''

```
I: +- and ()
II: +-*/
III: +-*/ and () 

so III works for all 3
```

```python
ops = {
    '+': lambda x: stack.append(x),
    '-': lambda x: stack.append(-x),
    '*': lambda x: stack.append(stack.pop() * x),
    '/': lambda x: stack.append(math.trunc(stack.pop() / x)) # int() also works
}
```

```python
class Solution:
    def calculate(self, s):
        stack = []
        num = 0
        prev_op = '+'
        ops = {
            '+': lambda x: stack.append(x),
            '-': lambda x: stack.append(-x),
            '*': lambda x: stack.append(stack.pop() * x),
            '/': lambda x: stack.append(math.trunc(stack.pop() / x)) # int() also works
        }

        for i, x in enumerate(s):
            # print(i, x) # debug

            if x.isdigit():
                num *= 10 # handle tens places
                num += int(x) # add the actual number
                # print(i, x, num) # debug
            elif x in ops:
                ops[prev_op](num) # op is actually the previous op and num is already calculated, we just push it on the stack
                # print(stack) # debug
                # reset
                num = 0
                prev_op = s[i]

            if i == len(s) - 1: # if we're at the end, we still need to add the last op we calculated
                ops[prev_op](num)
                
        return sum(stack)
```

## III - works for all 3
introduce `j` as the end pointer for a grouped expression
```python
class Solution:
    def calculate(self, s: str) -> int:
        stack = []
        num, op = 0, '+'
        
        i = 0
        while i < len(s):
            if s[i].isdigit():
                num = num*10 + int(s[i])
            elif s[i] in '+-*/':
                ops[op](num)
                num, op = 0, s[i]
            elif s[i] == '(':                                   # for BC I and BC III
                num, j = self.calculate(s[i+1:])
                i += j # the recursive call returns and we move past the grouped expression: (+j).
            elif s[i] == ')':                                   # for BC I and BC III
                ops[op](num)
                j = i + 1 # j represents the end of the grouped expression after it is parsed: ).
                return sum(stack), j
            i += 1

        ops[op](num)
        return sum(stack)
```

wrap it all in a helper method
```python
class Solution:
    def calculate(self, s):
        s += '$' # extra char to remove n-1 check
        def helper(stack, i):
            num, op = 0, '+'
            while i < len(s): # while loop to control i
                c = s[i]
                if c.isspace():
                    i += 1
                elif c.isdigit():
                    num = 10*num + int(c)
                    i += 1
                elif c == '(':
                    num, i = helper([], i+1) # move past (
                else: # '+-*/' or ')' or i == n-1 
                    ops[op](num)
                    num, op = 0, c
                    i += 1
                    if c == ')':
                        return sum(stack), i # return ans to parent who invoked recursion
            return sum(stack)
        return helper([], 0)
```