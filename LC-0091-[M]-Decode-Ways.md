```python
import numpy

s = "231"
print(' ', numpy.matrix(list(map(int, s))))
        
T = [0 for i in range(len(s) + 1)]
  
T[0] = 1
T[1] = 1 if s[0] != '0' else 0
print(numpy.matrix(T))
# 0 1 2 3
#   2 3 1
# 1 1 0 0

for i in range(2, len(s) + 1):
    print(f'i={i} s[i-1]={s[i-1]} T[i-1]={T[i-1]} s[i-2:i]={s[i-2:i]} T[i-2]={T[i-2]}')
    if s[i-1] != '0':
        T[i] += T[i-1]
    if 10 <= int(s[i-2:i]) <= 26:
        T[i] += T[i-2]

print(numpy.matrix(T))
```