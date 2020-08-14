Strings/Arrays
- hashmap of char/index to count
- two pointers
- sliding window (often with a hashmap and choose/unchoose pattern)
- stack
- binary search leftmost (first bad version, k closest)

Trees
- DFS
- bottom-up inverted-V if you need to process a lower descendant before its upper ancestor to get the answer (univalue, LCA)
- boundary walk if you need to track its predecessor (convert to DLL)
- stack iterative inorder, postorder

Graphs
- BFS: detect cross edge = cycle detection = bipartite (if cross edge on same level layer)
- topological sort

Intervals
- focus on the first 2 intervals to find the pattern, then loop it
- min/max
- case analysis
- sort by start times

Heap
- kth largest
- k closest
- merge k

Permutations
- next lexicographical permutation algorithm nayuki

Calculators
- stack to process the expression
- recursion/backtracking to try all possibilities or handle parens ()

Palindromes
- two pointers
- recursion

Reservoir Sampling
- random pick