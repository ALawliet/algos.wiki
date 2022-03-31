
        for x, y, w in E:
            G[x].append((y, w))
            G[y].append((x, w))
            
        def dfs(node, visited, gain, cost):
            if node == 0: self.ans = max(self.ans, gain)
            for neib, w in G[node]:
                if w <= cost:
                    # | to add unique elements into the seen set, without actually changing the seen set, as later we may backtrack from this path
                    dfs(neib, visited | set([neib]), gain + (neib not in visited) * values[neib], cost - w)

        self.ans = 0
        dfs(0, set([0]), values[0], maxTime)
        return self.ans
    
    def maximalPathQuality2(self, A, edges, maxTime):
        G = defaultdict(dict)

        for i, j, t in edges:
            G[i][j] = G[j][i] = t

        def dfs(i, seen, time):
            res = sum(A[j] for j in seen) if i == 0 else 0
            for j in G[i]:
                if time >= G[i][j]:
                    res = max(res, dfs(j, seen | {j}, time - G[i][j]))
            return res

        return dfs(0, {0}, maxTime)
```