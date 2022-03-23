        # O(n), O(n)
        counter = Counter(nums)
        num_is_dupe = map(lambda freq: freq > 1, counter.values())
        return any(num_is_dupe)
```