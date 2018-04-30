## Purpose
A wrapper class for the "Hiredis" library that facilitates data transfer between the client and the server.

## API Requirements
### Functionalities
Inserting and removing nodes from a given trie

Finding a target node within a given trie

Supporting get/request calls to the Redis server

### Data we'll be working with 
redisContext and tries

## Methods
### Use case 1:
Spellcheck team calls `valid_word(char*, trie*)`

API team calls `find(redisContext*, "TFIND trie* char*"): bool`

Trie team calls `TFIND(trie*, char*): bool`

### Use case 2:
Fulltext team calls `next_match(match* match): match*`

API team calls `find(redisContext*, "NEXT_ITEM trie* char"): bool`

Trie team calls `TRIE_SEARCH(char* word, trie_t* t): int`

### Use case 3:


## UML Diagram
Find the UML diagram attached. 
