DFS connected components
```python
class Solution:
    def accountsMerge(self, accounts: List[List[str]]) -> List[List[str]]:
        # index 0 = Account 0
        visited = [False] * len(accounts)
        email_to_accounts = defaultdict(list)
        res = []
        
        for i in range(len(accounts)):
            account = accounts[i]
            for j in range(1, len(account)):
                email = account[j]
                email_to_accounts[email].append(i)

        def dfs(i, emails):
            if visited[i]: return
            visited[i] = True
            for j in range(1, len(accounts[i])):
                email = accounts[i][j]
                emails.add(email)
                for neighbor in email_to_accounts[email]:
                    dfs(neighbor, emails)
                    
        for i in range(len(accounts)):
            if visited[i]: continue
            account = accounts[i]
            name = account[0]
            emails = set()
            dfs(i, emails)
            res.append([name] + sorted(emails))
            
        return res
```