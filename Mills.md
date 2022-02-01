<p align="center">
  <img src="https://github.com/rwarnking/pdf-games/blob/main/docs/images/mills.gif" width="50%"/>
</p>

# Game Rules
Mills is a turn based game for two players with two phases.
In phase 1 each player places 9 stones onto the field.
Afterwards each player is allowed to move one stone per turn to an connected cell.
In case a player was able to place a stone in such a way that a mill is constructed,
the player must remove an enemy stone. A mill consists of three stones in a line.
Should a player have only three stones left, the movement restriction are revoked.
As soon as one player has only 2 stones left or can not move a stone the player loses.

# Options

Besides restarting the game there are no further GUI elements that can alter the game
experience. But there are two information text fields to inform both player
about the amount of pieces they have still to place.

# Implementation Details

This section contains details on how the main functionalities were implemented.

## Setup

Different from most of the other games this one has no predefined grid layout,
but rather a game specific layout of 24 fields onto which stones can be placed.

### Create Field

Firstly a background is needed, visualizing the connections between the cells,
this is supposed to resemble this:

```
o-----o-----o
|     |     |
| o---o---o |
| |   |   | |
| | o-o-o | |
| | |   | | |
o-o-o   o-o-o
| | |   | | |
| | o-o-o | |
| |   |   | |
| o---o---o |
|     |     |
o-----o-----o
```

This background must be made with `tikz` (LaTeX) in advance since, since the javascript
elements do not have the option for drawing arbitrary shapes. 
For each `o` in the schematic a `TextField` is needed (24x).

These `TextField`s are indexed in a grid like fashion, allowing to connect them to 
callbacks in case of an `MouseDown` event. Furthermore the positions of these fields 
must be altered to match the positions expected from the layout. 
These positions are precalculated at startup (`BOX_POSITIONS`), each being 
dependent on the width and height of the area to draw in (PDF coordinates). 
Since the positions are distributed evenly, each of them can be calculated as a fraction
of the width and height.

```
const X_POS_16 = MIN_X_POS + (MAX_X_POS - MIN_X_POS) * 1/6;
const X_POS_26 = MIN_X_POS + (MAX_X_POS - MIN_X_POS) * 2/6;
const X_POS_H = MIN_X_POS + (MAX_X_POS - MIN_X_POS) * 0.5;
const X_POS_46 = MIN_X_POS + (MAX_X_POS - MIN_X_POS) * 4/6;
const X_POS_56 = MIN_X_POS + (MAX_X_POS - MIN_X_POS) * 5/6;
% same for y position
```

Now each box position is a combination of these fractions and the box size.

```
const BOX_POSITIONS = [
    % Example from the inner row
    [
        [X_POS_26 - BOX_S_H, Y_POS_46 + BOX_S_H, X_POS_26 + BOX_S_H, Y_POS_46 - BOX_S_H],
        ...
    ]
    ...
];
```

### `TextField` indexing

The cells are ordered in three rows and eight columns.
Each row contains all cells of one ring:

```
o1-------o2-------o3
|        |         |
|  m1----m2----m3  |
|  |     |      |  |
|  |  i1-i2-i3  |  |
|  |  |      |  |  |
o8-m8-i8    i4-m4-o4
|  |  |      |  |  |
|  |  i7-i6-i5  |  |
|  |     |      |  |
|  m7----m6----m5  |
|        |         |
o7-------o6-------o5

[
    [o1, o2, o3, ...],
    [m1, m2, m3, ...],
    [i1, i2, i3, ...],
]
```

This order was selected to allow for a simple mill check implementation.

## Game Logic

This section explains the game logic and what happens when a field is clicked on.

When clicking on a field there are three different states the game can be in:
1. Player needs to place a stone
2. Player needs to move a stone
3. Player needs to remove a stone

### Placing a Stone

In this game state the game first checks whether the selected field is already occupied,
in that case the input is rejected. Otherwise the player stone is placed and the player has
one stone less to place.

```
% Place stone
complField[m][n] = turn;
stonesToPlace[turn]--;
stones[turn]++;
```

Afterwards the game state is advanced if necessary. If both players have no stones left 
to place the game state is set to `MOVING` and if a mill was found it is set to `REMOVING`.

### Checking for a Mill

Given a stone that should be part of a potential mill, there are only two potential 
lines that need to be checked. One being vertical and the other being horizontal.
Due to the saving order in the array it only needs to be checked if the `n` coordinate
is even or uneven to know which neighbor cells need to be checked.

In this example `n` is even therefore only cell on the same ring need to be checked:
```
% Array with all cells
var ex1 = [
    0, 0, 0, 0, 0, ...
    1, 1, x, 1, 1, ...
    0, 0, 0, 0, 0, ...
];
```

In these two examples `n` is uneven therefore it would need to be in the center of the ring or
the mill would need to be spanning all three rings:
```
% Array with all cells
var ex2 = [
    0, 1, x, 1, 0, ...
    0, 0, 1, 0, 0, ...
    0, 0, 1, 0, 0, ...
];

var ex3 = [
    0, 0, 1, 0, 0, ...
    0, 1, x, 1, 0, ...
    0, 0, 1, 0, 0, ...
];
```

Using this principle it is only important to calculate the correct indices when testing.

```
if (n \% 2 == 0) {
    % Check in a line up and down with m, n beeing at the end of the line
    var n_m2 = (n + 8 - 2) \% 8;
    if (complField[m][n + 1] == p && complField[m][(n + 2) \% 8] == p ||
        complField[m][n_m2 + 1] == p && complField[m][n_m2] == p
    ) {
        return true;
    }
} else {
    % Check in a line up and down with m, n beeing at the center of the line
    var m_m1 = (m + 3 - 1) \% 3;
    var m_p1 = (m + 1) \% 3;
    if (complField[m][n - 1] == p && complField[m][(n + 1) \% 8] == p ||
        complField[m_m1][n] == p && complField[m_p1][n] == p
    ) {
        return true;
    }
}
```

### Move a Stone

If the game state expects the player to move a stone the current input is either saved 
as source position, or if there already is a source position, the input is used as target
position. Should there be no source position the input cell is checked for being
empty and an actual player piece, if that is the case the cell is highlighted and saved.

With an already saved source position the new input is checked for being the same cell and
disabling the highlight in that case. Otherwise the cell is ensured to be empty and a
neighboring position.

These neighbor positions are saved inside a predefined array containing all neighbors 
indices for each cell. Using this array, the source coordinates can simply used as index
and all neighbors can be compared to the new input. If there is a match the input is a
neighbor and therefore valid.

```
function isNeighbour(m, n) {
    for (var i = 0; i < NEIGHBOURS[m][n].length; i++) {
        var neighbour = NEIGHBOURS[m][n][i];
        if (neighbour[0] == lastClick[0] && neighbour[1] == lastClick[1]) {
            return true;
        }
    }
    return false;
}
```

OBACHT: Should the player only have three stones left the neighborhood check is not needed,
since the player can move his stone to any empty cell.

If the move is valid the move animation is started.
As soon as the animation finishes the new position is checked for being part of a mill.

### Remove a Stone

Every time a mill was constructed the game state is changed to `REMOVE`, allowing 
the current player to remove one enemy stone.
Therefore the player needs to make a selection, this input is checked for being 
a non empty cell and an enemy piece. If that is the case the piece is removed
and the game state is changed to either `MOVING` or `PLACING` depending on 
the amount of pieces both players have.

```
complField[m][n] = EMPTY;
nextTurn();
stones[turn]--;
```

### Game Over Check

Each time an action is taken, for example after a player placed a stone the game 
needs to check whether it is over. There are two conditions for this:
1. One player has less then three stones
2. One player can not make another legal move

Testing the first condition can be done, by saving and evaluating the amount of stones 
each player has on the field and how many stones are still left to be placed.

```
if (stones[P_1] + stonesToPlace[P_1] <= 2 || stones[P_2] + stonesToPlace[P_2] <= 2) {
    % gameover
}
```

To test if the player still can make a move all cells need to be iterated
and if a player piece is found its neighborhood is checked (`NEIGHBOURS` array).
It is sufficient if one single player piece can be found, that has an empty neighbor,
since the player can always make exactly that move.

```
for (var m = 0; m < ROWS; m++) {
    for (var n = 0; n < COLUMNS; n++) {
        % Check only cells with stones of this player
        if (complField[m][n] != player) {
            continue;
        }
        % Check all neighbours for beeing empty
        for (var i = 0; i < NEIGHBOURS[m][n].length; i++) {
            var neighbour = NEIGHBOURS[m][n][i];
            if (complField[neighbour[0]][neighbour[1]] == EMPTY) {
                return false;
            }
        }
    }
}
return true;
```

## Move Stone Animation

Besides drawing the field itself there is only one mayor visualization part:
the amination moving a stone from one position to another.

This animation is done by an interval used to linearly interpolate between the source 
and the target position.

```
% Get the cells for the rectangle
var src = this.getField("pos" + m1 + "-" + n1);
var tgt = this.getField("pos" + m2 + "-" + n2);
% Move the rectangle
var rect = [0, 0, 0, 0];
for (var i = 0; i < 4; i++) {
    rect[i] = tgt.rect[i] * timestep + src.rect[i] * (1.0 - timestep);
}
field.rect = rect;
```

The moved `TextField` must be additionally created, since all others are part of the 
complete field visualization and can not be moved without disrupting the visuals.
The additional cell is hidden most of the time and only visible when an animation takes 
place (`field.hidden = true`). 
It has to be noted, that as soon as the animation start,
the source cell needs to be emptied and redrawn while the animation cells text color 
needs to be adjusted to match the moving piece.

```
% Draw (remove) the start marble in the beginning
if (timestep >= 0.0 && timestep <= 0.0 + ANIMATION_OFFSET) {
    field.textColor = colors[turn];

    complField[m1][n1] = EMPTY;
    draw(m1, n1);
}
```

Finally when the `timestep` exceeds `1.0` the interval is cleared and the target position 
value is updated.