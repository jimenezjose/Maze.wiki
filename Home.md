Welcome to the Maze wiki!
Notes:

Maze reduction serialization. compression. 95% size reduction.
one cell is represented by 2 bits instead of 5 bytes (40 bits). (one byte per edge + newline)

```
(base) josejimenez: Maze (master)$ wc -c encodedMaze.txt 
    1286 encodedMaze.txt
(base) josejimenez: Maze (master)$ wc -c datafile
      72 datafile
```

Reduction from 1286 Bytes to 72 Bytes.