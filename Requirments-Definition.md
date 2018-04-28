## Purpose
The purpose of our API is to facilitate transfer data between the client and the server.

## API Requirements
### Functionalities
Inserting and removing nodes from the trie
Finding a target node within the given trie
Supporting calls to the Redis server
### Data we'll be working with 
strings, lists, nodes, tries, etc.

## Methods
### Use case 1:
Spellcheck team calls `valid_word(char*, trie*)`

API team calls `find(redisContext*, "TFIND trie* char*"): bool`

Trie team calls `TFIND(trie*, char*): bool`

## UML Diagram
Find the UML diagram attached. 
