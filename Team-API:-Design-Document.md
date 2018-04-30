## Purpose
Team API is building a high-level API to work with the 'trie' data structure implemented. Other teams will use the API to interact with tries. 

## Method
Given a shell command, retrieve or store data into the data structure on the Redis server via the Hiredis library.

## API Requirements
### Functionalities
Inserting and removing nodes from a given trie

Finding a target node within a given trie

Supporting get/request calls to the Redis server

### Data we'll be working with 
`redisContext` and `trie`s

## Methods
### Use case 1:
Spellcheck team calls `valid_word(char*, trie*)`

API team calls `find(redisContext*, "TFIND trie* char*"): bool`

Trie team calls `TFIND(trie*, char*): bool`

### Use case 2:
Fulltext team calls `next_match(match* match): match*`

API team calls `find(redisContext*, "NEXT_ITEM trie* char"): bool`

Trie team calls `TRIE_SEARCH(char* word, trie_t* t): int`

Trie team returns validated `match*`

### Use case 3:
Autocomplete team calls `define_new_word(char* pf, trie_t* dict): trie_t*`

API team calls `find(redisContext, "INSERT trie* char"): bool`

Trie team calls `insert_string(char* word, trie_t* t): int`

## UML Diagram
Find the UML diagram attached. 
