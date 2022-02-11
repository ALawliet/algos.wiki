```python
class Solution(object):
    def findDiagonalOrder(self, matrix):
        """
        :type matrix: List[List[int]]
        :rtype: List[int]
        """
        n_rows = len(matrix)
        n_cols = len(matrix[0])

        rc_to_diaglist = defaultdict(list)
        for r in range(n_rows):
            for c in range(n_cols):
                rc_to_diaglist[r+c].append(matrix[r][c])

        ans = []
        for rc, diaglist in rc_to_diaglist.items():
            if rc % 2 == 0:
                ans += reversed(diaglist)
            else:
                ans += diaglist
        return ans
```

```python
class Solution(object):
    def findDiagonalOrder(self, matrix):
        """
        :type matrix: List[List[int]]
        :rtype: List[int]
        """
        n_rows = len(matrix)
        n_cols = len(matrix[0])
        d = defaultdict(list)
		#loop through matrix
        for r in range(n_rows):
            for c in range(n_cols):
				#if no entry in dictionary for sum of indices aka the diagonal, create one
				#If you've already passed over this diagonal, keep adding elements to it!
                d[r+c].append(matrix[r][c])
		# we're done with the pass, let's build our answer array
        ans = []
		#look at the diagonal and each diagonal's elements
        for entry in d.items():
			#each entry looks like (diagonal level (sum of indices), [elem1, elem2, elem3, ...])
			#snake time, look at the diagonal level
            if entry[0] % 2 == 0:
				#Here we append in reverse order because its an even numbered level/diagonal. 
                [ans.append(x) for x in entry[1][::-1]]
            else:
                [ans.append(x) for x in entry[1]]
        return ans
```