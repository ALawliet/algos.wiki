Strings/Arrays
- hashmap of char/index to count
- two pointers (especially if the array is sorted)
- sliding window for continuous/contiguous (often with a hashmap and meet condition/undo condition pattern)
- stack (parens)
- binary search leftmost (first bad version, k closest)
- sort and keep track of current index to remove duplicates
- cyclic sort for missing or duplicates
- binary search rotated sorted arrays
- prefix sum

Recursion/Backtracking
- "generate", "try all possibilities"
- generate parens, subsets, permutations, n queens, sudoku

Trees
- DFS
- BFS
- bottom-up inverted-V if you need to process a lower descendant down to the leaves before its upper ancestor to get the answer (univalue, LCA, ancestor problems)
- boundary walk if you need to track its predecessor (convert to DLL)
- stack iterative inorder, postorder
- hashmap of columns for vertical order

Graphs
- BFS: detect cross edge = cycle detection = bipartite (if cross edge on same level layer)
- BFS shortest distance
- BFS/DFS number of connected components
- topological sort (Kahn's indegree)

Heap
- kth largest
- k closest
- merge k
- also try bucket sort or quickselect (k top frequent)
- smallerHalfMaxHeap and largerHalfMinHeap to find median
- minCostHeap and maxProfitHeap

Intervals
- focus on the first 2 intervals to find the pattern, then loop it
- min/max
- case analysis
- sort by start times

Calculators
- stack to process the expression
- recursion/backtracking to try all possibilities or handle parens () grouped expressions

Subsets/Permutations
- next lexicographical permutation algorithm nayuki
- BFS

Palindromes
- two pointers
- recursion

Random Pick
- reservoir sampling
- prefix sum and search

Math Tricks
- task scheduler
- continuous subarray sum
- count unique binary search trees (nth catalan number)