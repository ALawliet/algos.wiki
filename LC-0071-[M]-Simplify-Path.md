```python
`path.split('/')` translates '/' -> '' and handles '//' -> '/'

'//' and start and end '/' get included as '', but not the ones in between

"/a/../../b/../c//.//"
['', 'a', '..', '..', 'b', '..', 'c', '', '.', '', '']
```

```python
class Solution:
    def simplifyPath(self, path: str) -> str:

        # Initialize a stack
        stack = []

        # Split the input string on '/' as the delimiter
        # and process each portion one by one
        for token in path.split('/'):

            # If the current component is a '..', then
            # we pop an entry from the stack if it's non-empty
            if not token or token == '.': # // or /./
                # A no-op for a '.' or an empty string
                continue

            elif token == '..':
                if stack:
                    stack.pop()

            else:
                # Finally, a legitimate directory name, so we add it
                # to our stack
                stack.append(token)

        # Stitch together all the directory names together and prepend a /
        return '/' + '/'.join(stack)
```