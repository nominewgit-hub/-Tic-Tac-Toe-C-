# Tic-tac-toe in C++

A two-player console game with names, a running score and swapped turns after each round. This was an early C++ exercise and is no longer developed.

## Run it

You need a C++11 compiler such as g++, on Windows, Linux or macOS.

```bash
g++ -std=c++11 tic_tac_toe.cpp -o tic_tac_toe
./tic_tac_toe
```

## How to play

Players take turns typing a number from 1 to 9 to mark a square.

```text
 1 | 2 | 3
---+---+---
 4 | 5 | 6
---+---+---
 7 | 8 | 9
```

Type `r` during your turn to restart the round and swap who goes first. Type `e` to return to the menu.

## How it works

The board is a 3 x 3 character array. After every move, `check()` compares each row, column and diagonal to find a winner.
