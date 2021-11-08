# Minesweeper

<p align="center">
  <img src="docs/images/minesweeper.png" width="47%"/>
</p>

## Game rules

This is a logic-based puzzle game.
The goal is to reveal as many fields as possible without revealing a mine.
These mines are distributed randomly. Every time a field is revealed, it shows a counter
of how many mines are in its neighbourhood allowing for logical deduction where
a mine can be.
[more](https://de.wikipedia.org/wiki/Minesweeper)

## Options

The game can be restarted at any point via the gui using the specified mine percentage.
Furthermore, the selection mode can be toggled allowing for marking cells as potential mines or revealing a cell.

## Implementation details

This section contains details on how the main functionalities were implemented.

### Initialization

For the field a 2d-array is needed that saves three variables:
1. Is the field ```HIDDEN``` or ```VISIBLE```
2. Is the field a ````MINE``` or ```EMPTY````
3. Is the field ```LOCK```ed
At the beginning every cell should be ```[HIDDEN, EMPTY, !LOCK]```

After that, the mines need to be distributed. Consequently, the amount of mines is calculated and looped over.
For each mine a random position is generated. 

```
% OBACHT: In this example a mine might be placed at an already taken position.
var x = 0;
var y = 0;
for (var i = 0; i < mines; i++) {
    x = getRandomInt(FIELD_WIDTH);
    y = getRandomInt(FIELD_HEIGHT);
    complField[y][x][1] = MINE;
}
```

Afterwards, every cell of the array needs to be iterated over to calculate the mine count of the cell.
To that end, the neighbourhood is checked for mines and the counter of the cell (```complField[y][x][1]```) is increased,
leading to a ```0``` value (```EMPTY```) if there are no mines present or a value ```> 0``` if there are any. 

```
% For each field that is not a mine, calc the mine count
for (var x = 0; x < FIELD_WIDTH; x++) {
    for (var y = 0; y < FIELD_HEIGHT; y++) {
        % Ignore fields with mine on it
        if (complField[y][x][1] == MINE) {
            continue;
        }
        % Check the neighbourhood
        for (var xx = x - 1; xx <= x + 1; xx++) {
            for (var yy = y - 1; yy <= y + 1; yy++) {
                if (xx < 0 || yy < 0 || xx >= FIELD_WIDTH || yy >= FIELD_HEIGHT || (xx == x && yy == y)) {
                    continue;
                }
                % Adjust count
                if (complField[yy][xx][1] == MINE) {
                    complField[y][x][1]++;
                }
            }
        }
    }
}
```

### Reveal field

The player is able to click on a cell to select it; the ```x-y``` position is used to interact with the field.
Depending on the mode, the cell is either made ```VISIBLE``` or (un)```LOCK```ed.
If the cell is ```LOCK```ed, interactions other than un```LOCK```ing it are not possible.
When the revealed cell is a ```MINE``` the game is over and can only be restarted.
Otherwise the cell is revealed. If the value of this cell is ```EMPTY``` there are no mines nearby, therefore
the neighbourhood must be recursivly revealed untill there are no further ```EMPTY``` cells in the neighborhood.
This can be done using a stack.

```
var stack = [[x, y]];
% For each nh-field put it on a stack unless it is already visible.
% Iterate over the stack and reveal the fields.
while (stack.length > 0) {
    var elem = stack.pop();
    for (var xx = elem[0] - 1; xx <= elem[0] + 1; xx++) {
        for (var yy = elem[1] - 1; yy <= elem[1] + 1; yy++) {
            % Ignore out of bounds, same field and already visible
            if (xx < 0 || yy < 0 || xx >= FIELD_WIDTH || yy >= FIELD_HEIGHT ||
                (xx == elem[0] && yy == elem[1]) || complField[yy][xx][0] == VISIBLE) {
                continue;
            }
            % Reveal the field
            complField[yy][xx][0] = VISIBLE;
            % Adjust counter for each field
            revealed++;
            draw(xx, yy);
            % If it is a number then do not add it to the stack
            if (complField[yy][xx][1] != EMPTY) {
                continue;
            }
            stack.push([xx, yy]);
        }
    }
}
```

### Win condition

Every time a cell is revealed a counter needs to be increased. This counter allows to check how many
cells are already visible. When all cells that are not mines are visible, the game is won. Therefore
the counter is compared to ```#totalcells - #mines```.

### Drawing

Since the cell value (```complField[yy][xx][1]```) lies between ```0``` and ```8``` this value can be used directly to 
access a color array in which different colors are specified for each possible value. Furthermore, it is possible
to check for ```MINE``` or ```LOCK``` to specify a different visualization.