prereq: https://github.com/codewithsenpai/algos/wiki/LC-0323-%5BM%5D-Number-of-Connected-Components-in-an-Undirected-Graph
***

DFS connected components on the account indexes where the neighbors are the emails

---

```python
# i is the index of the account
[
["John", "johnsmith@mail.com", "john00@mail.com"], # Account 0
["John", "johnnybravo@mail.com"], # Account 1
["John", "johnsmith@mail.com", "john_newyork@mail.com"],  # Account 2
["Mary", "mary@mail.com"] # Account 3
]

# emails_accounts_map of email to account ID
{
  "johnsmith@mail.com": [0, 2],
  "john00@mail.com": [0],
  "johnnybravo@mail.com": [1],
  "john_newyork@mail.com": [2],
  "mary@mail.com": [3]
}
```

```python
class Solution:
    def accountsMerge(self, accounts: List[List[str]]) -> List[List[str]]:
        # i: [name/account, email1, email2, emailn...]
        visited = [False] * len(accounts)
        email_to_accounts = defaultdict(list)
        res = []
        
        for i, account in enumerate(accounts):
            for _, email in enumerate(account[1:]):
                email_to_accounts[email].append(i)

        def dfs(i, emails):
            if visited[i]: return
            visited[i] = True
            account = accounts[i]
            for _, email in enumerate(account[1:]):
                emails.add(email)
                for neighbor in email_to_accounts[email]:
                    dfs(neighbor, emails)
                    
        for i, account in enumerate(accounts):
            if not visited[i]:
                name = account[0]
                emails = set()
                dfs(i, emails)
                res.append([name] + sorted(emails))
            
        return res
```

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