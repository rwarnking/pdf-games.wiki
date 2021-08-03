# Sudoku

<p align="center">
  <img src="docs/images/sudoku.png" width="47%"/>
</p>

## Game rules

Sudoku is a logic-based number-placement puzzle.
The objective is to fill all empty spots with a digit from 1 to 9,
while the placements needs to follow these rules:
1. Each row can only contain each digit once
2. Each column can only contain each digit once
3. Each 3x3 block can only contain each digit once.

[more](https://en.wikipedia.org/wiki/Sudoku)

## Options

A new sudoku can be generated at any point via the gui using the specified amount of predefined cells.
Furthermore the solution of the current sudoku can be shown or a hint can be obtained yielding one revealed cell.
Shown solutions or hints as well as own input can be reset using the gui.
It is also possible to input an user defined sudoku.

## Implementation details

This section contains details on how the main functionalities were implemented.

### Initialisation

This game needs three arrays in the size of the gamefield to save all important data. These arrays are used for:
- the current state
- the start state
- the solution

Alternativly it would also be possible to recalculate the solution everytime the hint/solution button is used
but this would leed the redundant calculation if the user uses these function more than once, which might
happen espacially since the hint function is designed to be used mutliple times.
It might also be possible to only save the difference betwenn the three states, but to ease the implementation
this approach was not chosen.

In the beginning these arrays are initialised with ```EMPTY```,
afterwards the sudoku is generated and overrides these values.

#### Generate Sudoku

The algorithm looks like this:
1. Clear array (needed after restart)
2. Fill diagonal 3x3 matrices randomly.
```
% Randomises order of an array with numbers from 1 to 9
shuffle(numberArray);

var x = 0;
var y = 0;
% Assign each number to a field
for (var idx = 0; idx < numberArray.length; idx++) {
    % Wrap to next line - expects the lines to be 3 in length
    x = (offsetX + idx) \% BOX_WIDTH;
    y = offsetY + Math.floor(idx / BOX_WIDTH);
    complField[y][x] = numberArray[idx];
}
```
3. Fill rest by [solving the sudoku](https://github.com/rwarnking/pdf-games/wiki/Sudoku#solve-the-sudoku).
4. Remove K elements randomly
```
% Remove K elements randomly
% Get all possible position combinations
var positions = [];
for (var x = 0; x < NUMBERS; x++) {
    for (var y = 0; y < NUMBERS; y++) {
        positions.push([x, y]);
    }
}
var num_elements = this.getField("elemcount").value;
var rnd = 0;
for (var count = NUMBERS * NUMBERS; count > num_elements; count--) {
    % Draw and remove one random element from the positions array
    rnd = getRandomInt(positions.length);
    var elem = positions[rnd];
    complField[elem[1]][elem[0]] = EMPTY;
    positions.splice(rnd, 1);
}
```


### Solve the sudoku

Solving the sudoku is the most expensive operation of this application,
since it is necessary to check all possible combinations of inputs, until a 
valid solution was found.

OBACHT: The current user input is not used when solving the sudoku

To improve the speed the first step is to reduce the tested inputs to these
that are valid, meaning that first of all a list is created of all empty cells.
Only these can be changed. For each of these cells a list of candidates is
created which are guaranteed to not break the rules if they would be used.

OBACHT: If one of these candidate lists is empty the sudoku can not be solved.

```
% Create candidates for ONE empty cell
var candidates = [];
% Helper array to mark all numbers that are disallowed
var disallowed = [];
for (var i = 0; i < 9; i++) {
    disallowed.push(true);
}

% Check the row for all numbers that are set
% Set disallowed[num - 1] = false;
...
% Check the column for all numbers that are set
...  
% Check the box for all numbers that are set
...

% Get candidates
var tmpCnd = [];
for (var i = 0; i < disallowed.length; i++) {
    if (disallowed[i]) {
        tmpCnd.push(i + 1);
    }
}
candidates.push(tmpCnd);
```

In the main step all cells of the empty-list are iterated an filled.
Each iteration a new candidates is checked, by testing wether the field is still valid.
This is needed even though the list only contains numbers that were already checked, 
because the solution algorithm adds new values to the field and therefore
the numbers from the list might not be correct anymore.
For testing the field it is sufficient to only validate the last entered candidate.
If the candidate is valid the next space can be filled, otherwise an
other combination needs to be tested.
It is important to keep track which combination where already used.

In this implementation a loop is used which runs until all cells are filled.
Each time a non valid solution was found, all filled cells are returned to empty.
Therefore keeping the mainloop running. 
To move the test forward an additional array (```indices```) is used which keeps track of the currently
used index of every candidate for every empty cell (space). 
Everytime a value in the ```indices``` array is greater than the max amount of candidates for that cell
the index is returned to ```0``` and the next bigger index is increased.

```
% Complete algorithm
% Make list of all empty spaces
var spaces = getEmptySpaces();

% For each element in list find all candidates
var candidates = getCandidates(spaces);

% Setup and init candidate indices
var indices = [];
for (var i = 0; i < spaces.length; i++) {
    indices.push(0);
}
% Apply candidates
for (var idx = 0; idx < spaces.length; idx++) {
    complField[spaces[idx][1]][spaces[idx][0]] = candidates[idx][indices[idx]];

    % When the field is not valid increase indices and reset complField and idx
    if (!isFieldValid(spaces[idx][0], spaces[idx][1])) {
        var tmpIdx = idx;
        % This allows for checking all combinations:
        % For each index that is bigger than the candidates length 
        % is reset to zero. 
        for (; indices[tmpIdx] + 1 >= candidates[tmpIdx].length; tmpIdx--) {
            indices[tmpIdx] = 0;
        }
        % The first cell that is not bigger than candidate length is incremented
        indices[tmpIdx]++;

        % Reverse not valid solution
        for (var idx2 = 0; idx2 <= idx; idx2++) {
            complField[spaces[idx2][1]][spaces[idx2][0]] = EMPTY;
        }

        % Restart the idx counter since the solution for the spaces did not work
        idx = -1;
    }
}
```