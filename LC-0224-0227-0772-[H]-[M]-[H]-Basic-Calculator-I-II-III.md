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
class Solution:
    def calculate(self, s):
        stack = []
        num, op = 0, '+'
        ops = {
            '+': lambda x: stack.append(x),
            '-': lambda x: stack.append(-x),
            '*': lambda x: stack.append(stack.pop() * x),
            '/': lambda x: stack.append(math.trunc(stack.pop() / x)),
        }
        for i in range(len(s)):
            if s[i].isdigit():
                num = num*10 + int(s[i])
            if s[i] in '+-*/' or i == len(s) - 1:
                ops[op](num) # op is actually the prev op and num is already calculated
                # print(stack) # visualize
                num, op = 0, s[i] # reset
        return sum(stack)
```

## III - works for all 3
introduce `j` as the end pointer for a grouped expression
```python
class Solution:
    def calculate(self, s: str) -> int:
        def push(op, num):
            if op == "+": stack.append(num)
            if op == "-": stack.append(-num)
            if op == "*": stack.append(stack.pop() * num)       # for BC II and BC III
            if op == "/": stack.append(int(stack.pop() / num))  # for BC II and BC III
    
        stack = []
        num, op = 0, '+'
        
        for i in range(len(s)):
            if s[i].isdigit():
                num = num*10 + int(s[i])
            elif s[i] in '+-*/':
                push(op, num)
                num, op = 0, s[i]
            elif s[i] == '(':                                   # for BC I and BC III
                num, j = self.calculate(s[i+1:])
                i += j # the recursive call returns and we move past the grouped expression: (+j).
            elif s[i] == ')':                                   # for BC I and BC III
                push(op, num)
                j = i + 1 # j represents the end of the grouped expression after it is parsed: ).
                return sum(stack), j

        push(op, num)
        return sum(stack)
```