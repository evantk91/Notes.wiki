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
   * words overlap in storage which allows for memory to be saved.
   * we can check if a word exists in a trie

   ```
   function isWord(word) {
      let currentNode = trie;

      for(let i = 0; i < word.length; i++) {
         if(!currentNode[char]) {
            return false;
         }
         currentNode = currentNode[char];
      }
      reutrn currentNode['word_end'];
   }
   ```
## Tries as a class
* lets use classes to build a Trie
* we can implement a function that adds a word to the Trie and a function that returns true if the word exists

   ```
   class TrieNode {
      constructor() {
         this.isWord = false;
         this.children = {};
      }
   }

   class Trie {
      constructor() {
         this.root = new TrieNode();
      }

      add(word) {
         let currentNode = this.root;

         for(let i = 0; i < word.length; i++) {
            let char = word[i];
            if(!currentNode.children[char) {
               currentNode.children[char] = new TrieNode();   
            }
            currentNode = currentNode.children[char];
         }
         currentNode.isWord = true;
      }

      exists(word) {
         let currentNode = this.root;
         
         for(let i = 0; i < word.length; i++) {
            let char = word[i];
            if(!currentNode.children[char]) {
               return false;
            }
            currentNode = currentNode.children[char];
         }

         return currentNode.isWord;
      }
   }
   ```
* tries are helpful when dealing with sequential data, such as characters, words, or network nodes

