<p align="center">
  <img src="https://github.com/rwarnking/pdf-games/blob/main/docs/images/solonoble.png" width="47%"/>
</p>

# Game Rules
Solo noble (also called Peg solitaire) is a single player game,
in which the goal is to remove all but one marbles from the field.
The final marble shall be placed on the cell, that is empty at game start.
A marble can only be moved by jumping over another marble and onto an empty cell.
The jumped over marble is removed and it is not allowed to jump diagonal. 
[more](https://en.wikipedia.org/wiki/Peg_solitaire)

# Options

Besides restarting the game it is possible to one of multiple start configuration which
define how the marbles are distributed at the beginning of the game.

Possible options are:
- English
- European
- German
- Asymmetrical
- Diamond

Furthermore for each of these a solution can be requested, but this only works if the
player did not make any moves before the request. Alternatively the player can also 
input a list of moves that can be executed without manually selecting each marble.

Finally it is possible to export and import the current game state giving the player the 
option to save the game and reload it at a later stage.

# Implementation Details

This section contains details on how the main functionalities were implemented.

## Setup

All selectable configuration resemble a table or matrix that has unused slots for example in the
corners. Knowing this an array of the game field can be constructed (`complField`) and 
filled using predefined layouts. Such a layout might look like this:

```
const FIELDS = [
    [ % English
        [NONE, NONE,  NONE,  NONE,  NONE,  NONE,  NONE,  NONE, NONE],
        [NONE, NONE,  NONE,  FULL,  FULL,  FULL,  NONE,  NONE, NONE],
        [NONE, NONE,  NONE,  FULL,  FULL,  FULL,  NONE,  NONE, NONE],
        [NONE, FULL,  FULL,  FULL,  FULL,  FULL,  FULL,  FULL, NONE],
        [NONE, FULL,  FULL,  FULL, EMPTY,  FULL,  FULL,  FULL, NONE],
        [NONE, FULL,  FULL,  FULL,  FULL,  FULL,  FULL,  FULL, NONE],
        [NONE, NONE,  NONE,  FULL,  FULL,  FULL,  NONE,  NONE, NONE],
        [NONE, NONE,  NONE,  FULL,  FULL,  FULL,  NONE,  NONE, NONE],
        [NONE, NONE,  NONE,  NONE,  NONE,  NONE,  NONE,  NONE, NONE]
    ],
    ...
];
```

Besides the information if the position if `FULL`, `EMPTY` or `NONE` an index is saved
indicating the color that this marble should have. These colors are generated once at game start
using HSL color space, for easier distribution. To know how many colors are needed if every 
marble should have its own, the marble counts for each layout are available.

Mirroring the game field array on the JavaScript side, 
the corresponding `TextField`s on the LaTeX side are needed.
Each of these is connected to a callback responding to a `MouseDown` event.
To prevent cells that are `NONE` to also trigger these callbacks there `TextField` counterparts
are set to be hidden, resulting in them not being selectable.

## Game Logic

This section explains the game logic and what happens when a card is clicked on.

### Process Input

If a cell is clicked on, the `fieldClicked` callback is activated.
First the usual safety check is done, testing whether an animation is not finished.
Following this it is tested if there is currently no cell selected, in which case 
the input would be interpreted as a selection. 
A selection is only valid if the corresponding cell is `FULL`.

```
% Select cell if none selected
if (currentCell === null) {
    if (complField[y][x][0] == FULL) {
        currentCell = [x, y];
        highlight(x, y, true);
    } else {
        printInfoText("Cell empty and not selectable.");
    }
}
```

Otherwise the new input can either be the target position or a request to deselect the cell. 
In the latter case the new coordinates need to match the old once.

```
% Deselect cell
else if (currentCell[0] == x && currentCell[1] == y) {
    currentCell = null;
    highlight(x, y, false);
}
```

If this is also not the case the input should be the target position,
which is valid if it is `EMPTY` and has the right distance while the cell in between source
and target must be filled.

```
% If a cell if selected the new click is interpreted as the target cell
% Calculate wether it is a valid target
var diffX = currentCell[0] - x;
var diffY = currentCell[1] - y;
var absX = Math.abs(diffX);
var absY = Math.abs(diffY);

if (absX == 2 && absY == 0 || absX == 0 && absY == 2) {
    if (complField[y][x][0] == EMPTY) {
        var x2 = x + diffX / 2;
        var y2 = y + diffY / 2;
        % Actually do stuff if there is a marble to jump over
        if (complField[y2][x2][0] == FULL) {
            highlight(currentCell[0], currentCell[1], false);
            jump(x, y);
            currentCell = null;
        }
    }
}
```

### Game Over

The game is over as soon as there is only one marble left and it is in the correct position,
leading to a win of the player or if the player has no valid moves left disregarding the 
number of marbles still on the board. In this case the player can not win anymore.

These conditions are checked each time a jump finishes, while using the `currentMarbleCount` to 
test if there is only one marble left. Furthermore all marbles are iterated to ensure that 
there is still a move that the player can make.

```
% Example of how to calculate whether there is still a marble with a valid move on the board
function boardHasMove() {
    for (var x = 0; x < FIELD_WIDTH; x++) {
        for (var y = 0; y < FIELD_HEIGHT; y++) {
            if (complField[y][x][0] == FULL && hasMove([x, y])) {
                return true;
            }
        }
    }

    return false;
}

function hasMove(marble) {
    var x = marble[0];
    var y = marble[1];

    % Check each of the four directions + out of bounds
    if (x + 2 < FIELD_WIDTH && complField[y][x + 2][0] == EMPTY &&
        complField[y][x + 1][0] == FULL ||
        x - 2 >= 0 && complField[y][x - 2][0] == EMPTY && complField[y][x - 1][0] == FULL ||
        y + 2 < FIELD_HEIGHT && complField[y + 2][x][0] == EMPTY &&
        complField[y + 1][x][0] == FULL ||
        y - 2 >= 0 && complField[y - 2][x][0] == EMPTY && complField[y - 1][x][0] == FULL) {
        return true;
    }

    return false;
}
```

## Automatic Solving

Given the nature of this problem it suggests itself to try solving this riddle automatically. 
This can be done by testing all possible moves and record the moves while trying to 
achieve a valid solution. Unfortunately this requires testing a lot of possibilities,
since for each removed marble more spaces are empty and therefore more moves need to be tested.

This makes it unfeasible to just bruteforce all possible move sequences.
Instead a few optimization techniques can be used to reduce the amount of tested moves.

The first possible optimization is to mark solutions that do not or can not led to a solution.
For this a representation of the board can be generated using `1` for `FULL` cells
and `0` for `EMPTY` ones. If this board state is then achieved again by another move 
sequence no further moves need to be tested since it is already known for this board state 
that it can not reach a valid solution. 

Furthermore it is possible to not only check from the top of the move tree but also from the
bottom. This means, that instead of beginning with the board state that the player would 
encounter when starting the game, the algorithm also tests with a board state that is valid 
(one marble at the goal position) and does only reverse moves.
Using this all board states that led to a valid solution can be marked.
Now both steps only need to be done until the center layer of the tree.

Finally it is possible to remove board states and its move sequences 
that are the mirrored or symmetric version of another board state. 
This is already for the first move useful, 
since only one of the four possible moves needs to be tested, 
because the other three would yield symmetric board state.

Sadly all these techniques and probably any techniques that are not discussed here 
are rendered useless, since the JavaScript code of the PDF is simply to slow to test
enough move sequences to reliably obtain a solution for every possible board state.
In contrast to _normal_ JavaScript code the PDF version is already by a factor of 100 slower
when processing a few thousand combinations, resulting in the one finding possible solutions 
in a reasonable time while the other is not able to do that. 

Since this not really important I did not tried to figure out what the reason is behind the
slower execution, but if I would need to theory craft, I would argue that the PDF might not 
get the CPU time it needs to get similar speeds. This is mostly based on the fact that
a PDF is not made to run JavaScript updates repeatedly or do complex JavaScript calculations in
generell.

Resource links:
- [1](http://recmath.org/pegsolitaire/#prog)
- [2](https://github.com/danielsodkiewicz/PegSolitaireSolver)
- [3](https://markusthill.github.io/solving-peg-solitaire/)

## Move Animation

After selecting a source and a target position for a move, the marble at the source position
shall be moved to the target position, while passing over a cell with a marble on it.
To actually visualize this jump an interval is used, animating the positional change 
by interpolating both positions.

```
% Get the cells for the rectangle
var src = this.getField("pos" + x2 + "-" + y2);
var tgt = this.getField("pos" + x1 + "-" + y1);
% Move the rectangle
var rect = [0, 0, 0, 0];
for (var i = 0; i < 4; i++) {
    rect[i] = tgt.rect[i] * timestep + src.rect[i] * (1.0 - timestep);
}
field.rect = rect;
```

The moved `TextField` is an extra field added to be moved. It is hidden by default and 
only used to show this movement. Consequently the value of this `TextField` is filled 
with a marble and the color that the moved marble has.

At animation start the source marble cell is cleared such that it is `EMPTY` and redrawn
afterwards. Now the source position would appear to be empty, but since the animation field 
starts at the same position it seams like the marble is still there.

As soon as the marble reaches the center (`0.5`) of its jump the marble that is jumped over
is also removed, leading to a nice wiping motion were the marble just vanishes.

When the target position is reached the interval is cleared, the animation field is hidden again
and the marble data is assigned to the target cell in the `complField` array.

## Further features 

In this section a few smaller features are collected and explained.

### Show Solutions

As mentioned [here](#automatic-solving) it was not possible to auto generate solutions, but 
nevertheless for each selectable board type one solution was hard coded, that can be 
selected using the GUI but only works in the initial state of a board, when no marble was moved.

### Move Execution

The move execution allows the user to input a move sequence that shall be executed. 
Using an interval each move is processed individually until no moves are left.
The amount of moves is variable as long as there are no invalid moves are part of the input.

```
function animateMoves() {
    % Security measure to ensure no execution while move animation is running
    if (timestep != 0.0) {
        return;
    }
    % Stop the animation
    if (exeIndex >= exeMoves.length) {
        exeIndex = 0;
        app.clearInterval(runSol);
        return;
    }
    % Execute move by simulate a click on the cells
    fieldClicked(exeMoves[exeIndex][0], exeMoves[exeIndex][1]);
    fieldClicked(exeMoves[exeIndex][2], exeMoves[exeIndex][3]);
    % Reset the cell state if the move was not executable
    currentCell = null;
    highlight(exeMoves[exeIndex][0], exeMoves[exeIndex][1], false);
    highlight(exeMoves[exeIndex][2], exeMoves[exeIndex][3], false);
    exeIndex++;
}
```

To parse a solution a standard notation must be used. In this case the character notation
where a character is assigned to each selectable cell. 

```
var charRep = [
    [0, 0, 0, 0, 0, 0, 0, 0, 0],
    [0, 0, 0, 'a', 'b', 'c', 0, 0, 0],
    [0, 0, 'y', 'd', 'e', 'f', 'z', 0, 0],
    [0, 'g', 'h', 'i', 'j', 'k', 'l', 'm', 0],
    [0, 'n', 'o', 'p', 'x', 'P', 'O', 'N', 0],
    [0, 'M', 'L', 'K', 'J', 'I', 'H', 'G', 0],
    [0, 0, 'Z', 'F', 'E', 'D', 'Y', 0, 0],
    [0, 0, 0, 'C', 'B', 'A', 0, 0, 0],
    [0, 0, 0, 0, 0, 0, 0, 0, 0]
];
```

This allows the player to input pairs of characters:

```
ex,lj,ck,Pf,DP,GI,JH,mG,GI,ik,gi,LJ,JH,Hl,lj,jh,CK,pF,AC,CK,Mg,gi,ac,ck,kI,dp,pF,FD,DP,Pp,ox
```

This input string is split at the comma and then processed individually, by converting the
input character to an array index.
Sadly when searching an input character the complete `charRep` array must be iterated to 
obtain the correct position.

```
% Search for the currently wanted char in the table
% and return its coordinates
for (var y = 0; y < charRep.length; y++) {
    for (var x = 0; x < charRep[y].length; x++) {
        if (cell == charRep[y][x]) {
            return [x, y];
        }
    }
}
```

Alternatively the user can also input comma separated pairs of array indices (m1:n1-m2:n2):

```
1:3-3:3, 2:5-2:3, 2:2-2:4
```

Obacht: The character notation does only work for the English and the European layout!

### Export and Import Boards

Export and import are based on the use of an unique representation of the board state.
This representation is build using a binary number with each `1` representing a `FULL` cell
and each `0` representing an `EMPTY` cell. `NONE` cells are ignored.

```
function getUniqueCombination() {
    var arrayNum = 0;
    for (var x = 0; x < FIELD_WIDTH; x++) {
        for (var y = 0; y < FIELD_HEIGHT; y++) {
            if (complField[y][x][0] == NONE) {
                continue;
            }
            % Shift operation do not work - to many bits needed
            arrayNum *= 2;
            if (complField[y][x][0] == FULL) {
                arrayNum += 1;
            }
        }
    }
    return arrayNum;
}
```

Importing the field just reverses this process, by continuously iterating the generated 
number from back to front. Each time a `1` can be found the cell is marked as `FULL`.

```
function toField(combination) {
    var res = combination;
    % Iterate from back to front because of leading zeros
    for (var x = FIELD_WIDTH - 1; x >= 0; x--) {
        for (var y = FIELD_HEIGHT - 1; y >= 0 ; y--) {
            if (complField[y][x][0] == NONE) {
                continue;
            }

            var val = res \% 2;
            if (val == 1) {
                complField[y][x][0] = FULL;
                res -= 1;
            } else {
                complField[y][x][0] = EMPTY;
            }
            res = res / 2;
        }
    }
}
```

OBACHT: Since `NONE` cells are ignored when exporting the correct layout must be selected
when importing to obtain the correct result. In case the number of `FULL` cells exceeds 
the number of possible positions given by the layout an error message will be displayed. 
