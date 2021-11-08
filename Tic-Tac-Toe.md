# Tic Tac Toe

<p align="center">
  <img src="docs/images/tictactoe.png" width="47%"/>
</p>

## Game Rules

Tic-Tac-Toe is a turn-based multi-player strategy game.
Each player has a symbol which is used to mark parts of the field.
The symbol is used to create a connected line of usually three symbols.
The player who is able to create such a line first wins.
[more](https://en.wikipedia.org/wiki/Tic-tac-toe)

## Options
The game can be restarted at any point and each field can be clicked on to select it.

## Implementation Details

This section contains details on how the main functionalities were implemented.

### Initialization and Restart

A simple 2D array for the field is needed and initialized with ```EMPTY``` (0).
To improve the visual quality, this implementation uses UTF-8 instead of
ASCII symbols. This is done by defining an array of hexcodes for selected symbols.

OBACHT: Only a few UTF-8 symbol codes work!

```
% Symbol array (for each player)
const PLAYER_SYMBOLS = [
    0x2717,
    0x274D,
    0x2730,
    0x2752,
    0x271C
];
```

These can then be written to the field value:
```
field.value = String.fromCharCode(PLAYER_SYMBOLS[0]);
```

### Mark a Slot

The main functionality is to mark one cell at a given position ```x-y``` for the current player.

To that end, the ```playerIdx``` is written to the field array at the given position.
Afterwards, the field needs to be redrawn, but since only one field changed it is sufficient
to only update this one cell (```draw(x, y);```).

OBACHT: Marking a cell should only take place when the slot is empty and the game is not yet over.

### Drawing

Using the ```playerIdx``` that is written into the field array allows to directly
access the ```PLAYER_SYMBOLS``` and write the correct symbol directly into the current cell value.

```
function draw(x, y) {
    var field = this.getField("pos" + x + "-" + y);
    field.delay = true;
    var value = complField[y][x];

    field.textColor = COLORS[value - 1];
    field.value = String.fromCharCode(PLAYER_SYMBOLS[value - 1]);
}
```

OBACHT: It is also possible to use a ```HIGHLIGHT_COLOR``` to mark the last selected cell.

### Game Over

The game is over when either the field is completely full or one player was able to connect the 
specified amount of symbols (3) in a row. 

To have a connected line, it can be tested if there are X successive stones in one of the 8 possible directions (top, bot, left, right, diagonals). By testing positions, starting from the `current_position - X * dir` upto `current_position + X * dir`, it is possible to reduce the tested directions to 4, since each direction is mirrored (symmetrical) to one other direction. When a direction is selected and the positions are iterated over, the number of successive stones is counted. If there is a stone that does not have the same index as the `current_position` then the counter is reset to 0. Therefore the counter is greater or equal to 3 if a line was found. This needs to be done for all 4 directions.

```
function checkForWinner(x, y) {
    var count = 0;
    var maxCount = 0;
    % Define directions
    var directions = [
        0, 1,
        1, 1,
        1, 0,
        1, -1
    ]
    % Iterate over directions
    for (var dirIdx = 0; dirIdx < directions.length; dirIdx += 2) {
        count = 0;
        maxCount = 0;
        % Count succeeding stones
        for (var wp = -WINNING_PIECES + 1; wp < WINNING_PIECES; wp++) {
            var nx = x + directions[dirIdx] * wp;
            var ny = y + directions[dirIdx + 1] * wp;
            % Border check
            if (nx < 0 || nx >= FIELD_WIDTH || ny < 0 || ny >= FIELD_HEIGHT || 
                complField[ny][nx] != playerIdx
            ) {
                % Reset counter when line is broken
                count = 0;
            } else {
                count++;
                maxCount = count;
            }
        }
        % When there were enough pieces, a winner was found
        if (maxCount >= WINNING_PIECES) {
            return playerIdx;
        }
    }
    return 0;
}
```