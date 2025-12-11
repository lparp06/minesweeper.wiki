Created by Leah Parparov for ECE 287 @ Miami University (Fall 2025)

# Table of Contents
1. [Minesweeper](#Minesweeper)
2. [History of the Game](#History-of-the-game)
3. [High-Level Problem and Background Info](#High-level-problem-and-background-info)
# Minesweeper
## High-Level Description of Problem
The goal of this project was to implement the classic puzzle game Minesweeper on an FPGA platform. The problem involves designing hardware logic that can generate a minefield, handle user input, and enforce the rules of the game. The deliverable is a fully-functioning Minesweeper game rendered on screen and controlled by switches and keys.
## Relevant Background Info
Minesweeper is a logic-based puzzle game released by Microsoft in the 1990s. Players uncover tiles in an empty grid to reveal an empty space, a number, or a mine. The number represents how many mines are adjacent to that tiles. \
\
The rules of the game:
1. The grid contains randomly placed mines. 
2. A user's first reveal cannot be a mine, and neither can any of its neighboring tiles. 
3. Empty tiles trigger an automatic reveal of neighboring tiles until there are no more adjacent tiles. 
4. Users can right-click a tile to flag it if they believe it is a mine. 
5. The game is won when all non-mine tiles are revealed and lost when the user reveals a mine. 
\ 
In order to implement the game of Minesweeper in hardware, I had to translate these rules into several modules that interacted with one another to ensure correct game logic while meeting the time and resource constraints of the FPGA.