<p align="center">
  <img src="https://github.com/rwarnking/pdf-games/blob/main/docs/images/matchthree.gif" width="50%"/>
</p>

# Game Rules
The goal of this game is remove as many symbols as possible, by switching the content of 
two neighboring cells and creating groups of at least three identical and connected
symbols (switching is only possible if a group is created). 
When removing such a group the player gains points and the empty slots are refilled
by moving all cells above the empty spaces down, similar to stones falling down. 
New empty cells at the top row are randomly refilled. 
This might led to cascading events in which groups are removed, attributing additional
points to the player. 
Depending on the selected options the game might have special cells, like bombs or unremovable
cells.

# Options

Besides restating the game it is possible to customize the level.
Possible customizations are the number of symbols that are displayed, ranging from 5 to 8
different symbols.
Furthermore it can be selected whether the symbols should be numbers, ASCII symbols or UTF8
symbols, and whether the symbols should be colored.
As special cell there are the following options:
- Breakable twice, cells that need to be matched twice to be removed
- Unbreakable, cells that can be matched unlimited without changing
- Bombs, cells that delete the neighborhood when matched
- Obstacle, empty cells, that can neither be matched nor moved

Finally to allow for swapping two cells it is possible to select one and drag it in the
direction that the cell should be swapped in.

# Implementation Details

This section contains details on how the main functionalities were implemented.

## Setup

Besides generating random colors using the HSL color space for each symbol,
the set up of the game includes the following steps:
- Prepare internal representation
- Cleanup representation from groups
- Calculate direction information

### Internal Field Representation

To save the current game state an array with the dimensions `FIELD_WIDTH` and 
`FIELD_HEIGHT` is needed. The information saved for each cell are:
- Its symbol index
- The amount of identical symbols in each direction
- The type of cell it is (`NORMAL`, `UNBREAKABLE`, `BOMB`)

The symbol index is generated randomly, while the cell type is altered afterwards
by selecting random cell positions and adjusting there type.

### Field Cleanup

Since the starting state is generated randomly the field can already contain groups.
This should not happen and therefore the initial generated field is cleaned, 
by iterating all cells and checking if there are two neighbors in a line with the same
symbol index. If so the cell is assigned a new symbol index. The new selected symbol
must not match with any of the neighbor symbols to prohibit the creation of new groups.
Iterating the neighbors and saving all used symbols allows to select an unused symbol
at random. This is also the reason why there needs to be at least five symbols in the game,
since otherwise there might not be an unique replacement symbol.

### Calculate Direction Information

The direction information (`dirCount`) are used to check if a cell is part of a group.
By counting the number of cells with the same symbol in each of the four directions
without being interrupted by a different symbol, it can be calculated whether the origin
cell is part of a group.

```
var counterTB = dirInfo[directionTop] + dirInfo[directionBottom];
var counterLR = dirInfo[directionLeft] + dirInfo[directionRight];
if (couterTB > 1 || counterLR > 1) {
    group = true;
}
```

To accumulate these information a loop for each direction is started iterating all
cells in that direction until either the field borders are reached (out of bounds)
or a different symbol is encountered. Every identical on until the loop is broken is counted.

```
% Calc init position
var nX = x + dirX;
var nY = y + dirY;
% Check for out of bounds
while (nX >= 0 && nX < FIELD_WIDTH &&
    nY >= 0 && nY < FIELD_HEIGHT
) {
    % Check the symbol
    if (complField[nY][nX][0] === symb) {
        count++;
    } else {
        break;
    }
    nX += dirX;
    nY += dirY;
}
```

### Adding Callbacks

To allow the player to select and swap the content of two cells the corresponding
callbacks are needed.
The first triggering when the player clicks on a field (`MouseDown`), while
the second needs to recognize if the player moved to another cell after selecting one.
This is done using the `MouseEnter` event.

OBACHT: The cells are not allowed to be `readonly` since the `MouseEnter` event does not
trigger for these cells.

## Game Logic

This section explains the complete process from clicking on a cell up to
the stone removal.

### Field Clicked

Clicking on a field is only processed if the game is not in a chain reaction and 
the cell is a valid selection (unlike an `OBSTACLE`).
If no cell was previously selected the clicked on cell coordinates are saved and 
highlighted. Otherwise a cell was already selected, in this case it is checked
if the coordinates match the selected, if so the selection is revoked.

### Swap Cell Content

For swapping two cell contents it is necessary that there is a selected cell.
In that case the input coordinates from the `MouseEnter` event are used as the 
target cell. But before allowing a swap both cells must be checked if they are allowed 
to be swapped, since there are special cell types, like `BOMB`s that can not be moved.

Should the input coordinates are not diagonal to the selected cell the swap is attempted.

```
% Check that only the 4-neighbourhood is valid
if (Math.abs(x - x2) + Math.abs(y - y2) == 1) {
    ...
}
```

In this case both positions of the `complField` array are swapped.
Finally it is tested if the swap led to a match, since the rules dictate that a swap can
only occur if a match is created by swapping.
If no match is found the swap is reverted, otherwise the cells are redrawn and
the `replaceStones` animation is started.

### Removing Groups

Removing a group usually leads to the corresponding cells in the `complField` being cleared,
but there are some special cases. For one the cell might be of type 
`UNBREAKABLE` or `BREAKTWICE` and therefore should not be cleared. 
Alternatively the cell might be a bomb making it necessary to also clear the neighborhood.

OBACHT: All cells that will be removed are highlighted.

### Group Chain Reaction

Filling the created empty cells is done by dropping the stones that lie above 
the empty spot. This can led to new groups forming,
making additional group-checks mandatory.
Therefore it is inevitable to repeatedly check for new groups until none are found 
and all empty spots are filled. This cascading motion suggests the use of an interval.

The used interval first checks if the last iteration removed an stones, if that is not the
case the interval can be cleared.

```
if (!stonesRemoved) {
    inChainReaction = false;
    app.clearInterval(run);
    return;
}
```

Otherwise the direction information of each cell are recalculated. This is needed, since 
the last iteration might have changed these counts due to dropping and respawning stones.
Afterwards all cells are checked for potential groups and therefore stone removals.
When all groups were removed all columns are processed to drop the stones and respawn 
new ones at the top.

```
stonesRemoved = false;
% Check all cells for stone removal
checkAllForStoneRemoval();

% Iterate all columns and check if they changed and need a drop
for (var c = 0; c < changedColumns.length; c++) {
    % Drop and add stones
    dropAndAddStones(c);
}
```

OBACHT: To show which groups will be removed, they are highlighted beforehand.
To allow the user to see this a state is added (`chainState`) that
indicates if the groups should also be removed in this interval iteration 
or just be highlighted.

OBACHT: The `changedColumns` array can be used to mark column that were altered
allowing to skip unchanged columns.

### Dropping and Respawning Stones

When checking a column for potential drops each cell from bottom to top needs to be
iterated. If an empty cell is found the cells above it are inspected, if one of these
is non empty it is swapped with the currently processed cell.
With this the empty spot successively moves to the top of the field.
In case no non empty cell could be found a new symbols is generated.
Different from the field creation at the beginning of the game new symbols are not 
checked for being part of a group therefore allowing the aforementioned chain reactions.

```
% Iterate each field of a column
for (var y = FIELD_HEIGHT - 1; y >= 0; y--) {
    % If there is no symbol in this cell
    if (complField[y][x][0] === EMPTY) {
        % Check all fields above the current cell
        var y2 = y - 1;
        for (; y2 >= 0; y2--) {
            % If there is a non emtpy, moveable cell swap values
            var type = complField[y2][x][2];
            if (complField[y2][x][0] !== EMPTY) {
                % SWAP
                ...
                % Cancel loop to prevent override
                break;
            }
        }
        % If the loop did not find a symbol a new one is needed
        if (y2 === -1) {
            ...
        }
    }
```
