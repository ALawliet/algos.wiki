```python
def find_word_concatenation(str1, words):
  # if len(words) == 0 or len(words[0]) == 0:
  #   return []
  freq = Counter(words)
  res = []
  word_len = len(words[0])
  for i in range((len(str1) - len(words) * word_len)+1):
    seen = Counter()
    for j in range(len(words)):
      next_word_index = i + (j * word_len)
      # Get the next word from the string
      word = str1[next_word_index:next_word_index+word_len]
      if word not in freq:  # Break if we don't need this word
        break
      # Add the word to the 'words_seen' map
      seen[word] += 1
      # No need to process further if the word has higher frequency than required
      if seen[word] > freq.get(word, 0):
        break
      if j + 1 == len(words):  # Store index if we have found all the words
        res.append(i)
  return res
```