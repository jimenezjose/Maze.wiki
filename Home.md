Welcome to the Maze wiki!
Notes:

Maze reduction serialization. compression.
one cell is represented by two bits instead of 2 bytes (16 bits).

```
(base) josejimenez: Maze (master)$ du -h encodedMaze.txt 
4.0K    encodedMaze.txt
(base) josejimenez: Maze (master)$ du datafile 
8       datafile
```

Reduction from 4 KB to 8 Bytes