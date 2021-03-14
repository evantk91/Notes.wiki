## Introduction
* Case study:
   * we want to build software that provides spell check
   * will only say if a word is valid or not
   * simpliest solution is a hashmap of all known words
   * a trie can be used  to decrease memory usage
   
   ```
   let trie = {
      'a': {
         'd': {
            'd': {'wordEnd': True},
            'wordEnd': False},
         'wordEnd': False},
      'h': {
         'i': {'wordEnd': True},
         'worldEnd': False}}
   ```