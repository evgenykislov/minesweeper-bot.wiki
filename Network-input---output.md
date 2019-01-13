## Input parameters:
The state of the surrounding cells:
* nearest (first) circle (enumerate all cells starting from the top left corner,  counterclockwise)
* second circle
* etc.

Each cell is described by the following parameters (-1 there isn't indication, 
1 the indication is present):
1. cell into field
2. cell with mine
3. opened cell
4. cell with nearest 1 bomb
5. cell with nearest 2 bombs
6. cell with nearest 3 bombs
7. cell with nearest 4 bombs
8. cell with nearest 5 bombs
9. cell with nearest 6 bombs
10. cell with nearest 7 bombs
11. cell with nearest 8 bombs

Examples:

The cell outside the playing ground: -1, -1 ... -1

The cell is marked (or is really) with a mine: 1, 1, -1 ... -1

The cell is not open and without mine marking: 1, -1, -1, -1 ... -1

The cell is open and there are 0 mines near: 1, -1, 1, -1 ... -1

...

The cell is open and there are 2 mines near: 1, -1, 1, -1, 1, -1 ... -1

Output Parameters:
1. Cell without mine -1: 1
2. Cell with mine -1: 1
3. Cell with unknown contents -1: 1
