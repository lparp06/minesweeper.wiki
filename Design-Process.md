
# Design Process

I followed Dr. Jamieson's advice for building my project through the spiral model and constantly debugging my work by adding features on top of one another to ensure a successful project. In this section, I will detail the steps I took to build Minesweeper on the FPGA.

### 1. Figuring out the VGA
Dr. Jamieson provided a set of starter code to help us play with the VGA to determine how it worked. After examining the code provided in the first folder, I determined how to fix one color onto the screen. My next goal was changing the size of the board - I wanted a square background. I decided to modify the driver itself in order to produce a 480 x 480 active pixel display. This was the only line of code I modified in the driver.

### 2. UI & Game Design
My next step was building a background to build the game on. As an avid enjoyer of Google Minesweeper, I decided to base the UI on Google's game rather than the classic 1990s Minesweeper design. This was my inspiration for the green checkerboard design used in the background. 

### 3. Tile Selection
In order to reveal a tile, a user needs to be able to select it. My next goal after building the checkerboard pattern was to create a cursor surrounding each tile and controlled by the keys on the FPGA. 

### 4. First Mine Map
Next, I decided to hardcode an 8 x 8 map with 10 mines in order to test the rest of my program on until I was satisfied enough to randomize the map. This eventually became problematic because I associated the rest of my code with the assumption I would be using this map. When I wanted to lower my compile time and use a 4 x 4 board, I had to change my numbers to be based on parameters rather than hardcode the exact number needed per file.

### 5. Reveal and Flag
I attached two switches to the reveal and flag actions. I made sure that reveal showed mine tiles as red and empty ones as white, while flag changed the selected tile color to orange. 

### 6. Adjacency Numbers
I needed to be able to calculate the number of mines adjacent to each tile and be able to display these numbers on the game board. I will detail the exact structure I picked in the design section. Long story short, I calculate the number of mines neighboring a tile and store this 4-bit value in a larger bus. At this stage in my build, I displayed each number with an associated color. 

### 7. Flood-Fill
In Minesweeper, when an empty (0 mines adjacent) tile is revealed, its neighboring tiles are recursively revealed until there are no more adjacent empty tiles. This was the most difficult part of building the game - I struggled to convert the process, which I thought of recursively, into a finite state machine written in Verilog. 

### 8. Random Maps
Once I (finally) got the flood fill to work, I moved onto building a module that created a random map for each play. Instinctively, I moved to using the LFSR design we were taught in class. However, in Minesweeper, an important rule is that the first click of each game cannot be a mine, and neither can any of its neighbors. I needed to ensure that the map was not created until the player's first click was registered by the board.

### 9. Aesthetics
Once I got the entire game to work, I started working on the aesthetics of the game. I created start and two end screens (one for a win, and one for a loss). I also changed the colors representing adjacency numbers to the actual numbers. 

# Specifications

This game is built to run on an Altera DE2-115 FPGA board. It is written in Verilog and was synthesized in Quartus. 