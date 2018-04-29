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

## UML Diagram
Find the UML diagram attached. 
