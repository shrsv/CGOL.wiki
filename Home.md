# CGOL Basics

+ CGOL = Conway's Game Of Life
+ GOL is a cellular automaton
+ GOL requires no player
+ GOL requires input only at the beginning -- an initial configuration.
+ GOL has a universe
+ The universe of GOL is a simple, infinite grid
+ The grid is made up of cells
+ A cell can have one of two possible states: ALIVE or DEAD
+ Cells can interact with each other
+ One cell can interact with its 8 neighbours
+ The 8 positions for the 8 neighbours are: top, top-right, right, bottom-right, bottom, bottom-left, left, top-left
+ GOL includes the concept of time
+ Time is discrete
+ Each step of time is called a tick
+ Time starts at 0
+ Time goes on like 1, 2, 3, etc.
+ Time 0 contains the initial configuration
+ Time 1 is called the First Generation
+ Time 2 is called the Second Generation (... and so on)
+ First generation is created by applying the rules simultaneously
+ GOL has 4 rules
+ Rule of Under-population: live cell with 0 or 1 live neighbour dies
+ Rule of Perfect-population: live cell with 2 or 3 neighbours lives
+ Rule of Over-population: live cell with 4 or more live neighbours dies
+ Rule of Reproduction: dead cell with exactly 3 neighbours becomes alive
+ At every tick, the rules are applied simultaneously
+ This is the game of life

