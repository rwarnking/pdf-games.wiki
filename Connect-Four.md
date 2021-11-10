<p align="center">
  <img src="https://github.com/rwarnking/pdf-games/blob/main/docs/images/connect_four.png" width="47%"/>
</p>

# Game Rules

Each player selects a column via the GUI where a stone should be placed. Every stone has the corresponding player color to indicate to whom
it belongs. The goal is to align a set amount of stones (usually 4) in a connected line. The player who achieves this first wins.
Therefore, it is not only important to align your own stones in a line, but also to disturb potential lines of other players.
[more](https://en.wikipedia.org/wiki/Connect_Four)

# Options
The game can be restated at any point. Other than that, the player can select the column they want to add a stone to.

# Implementation Details

This section contains details on how the main functionalities were implemented.

## Initialization

To save the current state of the field an array of ```width * height``` is needed in which the current player index is saved.
In the beginning each index is 0 since no one has placed a stone yet. When a slot is selected, the corresponding field in the array is set 
to the player index, which also allows indexing an array for player colors directly (```colors[field[x][y] - 1]```).

## Row Selection
The column (x) to which a stone should be added is selected by the GUI, but the row (y) needs to be calculated, since the player is neither allowed nor able to choose it themself. This is done by iterating from the top of the column downwards until a taken slot is found or the bottom is reached.
This is possible since stones can't be removed and therefore the space above the top stone is the sought row position.

```
% Obacht: In this example 0 is the topmost position, the function returns -1 if the column is full
function getYFromX(x) {
    for (var y = 0; y < FIELD_HEIGHT; y++) {
        if (complField[y][x] != EMPTY) {
            return y - 1;
        }
    }
    return FIELD_HEIGHT - 1;
}
```

## Win Condition

Many games have a condition that concludes the game and possibly lets someone win.
In this example, a player needs to have four stone in a connected line.
This needs to be checked after every completed move, but only for the current player since any other player would
already have won in a previous turn if the player had been successful. Furthermore, only the last added stone
needs to be part of the line for the same reason.

To have a connected line, it can be tested if there are X successive stones in one of the 8 possible directions (top, bot, left, right, diagonals).
By testing from the ```current_position - X * dir``` upto ```current_position + X * dir``` it is possible to reduce the tested
directions to 4, since each direction is mirrored (symmetrical) to one other direction.
When a direction is selected and the positions are iterated over, the number of successive stones is counted; if there is a stone that does not have 
the same index as the ```current_position```, then the counter is reset to 0. Consequently, the counter is greater or equal to 4 if a line was found.
This needs to be done for all 4 directions.

```
function checkGameover(x, y) {
    var count = 0;
    var maxCount = 0;
    % Define directions
    var directions = [
        0, 1,
        1, 1,
        1, 0,
        1, -1
    ]
    % Iterate directions
    for (var dirIdx = 0; dirIdx < directions.length; dirIdx += 2) {
        count = 0;
        maxCount = 0;
        % Count succeeding stones
        for (var wp = -WINNING_PIECES + 1; wp < WINNING_PIECES; wp++) {
            var nx = x + directions[dirIdx] * wp;
            var ny = y + directions[dirIdx + 1] * wp;
            if (nx < 0 || nx >= FIELD_WIDTH || ny < 0 || ny >= FIELD_HEIGHT || complField[ny][nx] != activePlayer + 1) {
                count = 0;
            } else {
                count++;
                maxCount = count;
            }
        }
        if (maxCount >= WINNING_PIECES) {
            gameover = true;
        }
    }
}
```

