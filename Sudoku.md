<p align="center">
  <img src="https://github.com/rwarnking/pdf-games/blob/main/docs/images/sudoku.gif" width="50%"/>
</p>

# Game Rules

Sudoku is a logic-based number-placement puzzle.
The objective is to fill all empty cells with a digit from 1 to 9,
while the placements needs to follow these rules:
1. Each row can only contain each digit once
2. Each column can only contain each digit once
3. Each 3x3 block can only contain each digit once.

[more](https://en.wikipedia.org/wiki/Sudoku)

# Options

A new sudoku can be generated at any point via the gui using the specified amount of predefined cells.
Furthermore the solution of the current sudoku can be shown or a hint can be obtained yielding one revealed cell.
Shown solutions or hints as well as own inputs can be reset using the gui.
It is also possible to input a user defined sudoku.

# Implementation Details

This section contains details on how the main functionalities were implemented.

## Initialization

This game needs three arrays in the size of the gamefield to save all important data. These arrays are used for:
- the current state
- the start state
- the solution

Alternativly it would also be possible to recalculate the solution every time the hint/solution button is used,
but this would lead to redundant calculations if the user calls these functions more than once, which is likely
to happen since the hint function is designed to be used mutliple times.
It would also be possible to only save the difference between the three states, but to simplify the implementation
this approach was not chosen.

In the beginning these arrays are initialised with `EMPTY`,
afterwards the sudoku is generated and overrides these values.

### Generate Sudoku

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

## Solve The Sudoku

Solving the sudoku is the most expensive operation of this application,
since it is necessary to check all possible combinations of inputs until a 
valid solution is found.

OBACHT: The current user input is not used when solving the sudoku

To improve the speed the first step is to reduce the tested inputs to those
that are valid, meaning that first of all a list is created of all empty cells.
Only these can be modified. For each of these cells a list of candidates is
created which are guaranteed to not break the rules if they would be used.

OBACHT: If one of these candidate lists is empty the sudoku can not be solved.

```
% Create candidates for ONE empty cell
var candidates = [];
% Helper array to mark all numbers that are disallowed
var disallowed = [];
for (var i = 0; i < 9; i++) {
    disallowed.push(false);
}

% Check the row for all numbers that are set
% Set disallowed[num - 1] = true;
...
% Check the column for all numbers that are set
...  
% Check the box for all numbers that are set
...

% Get candidates
var tmpCnd = [];
for (var i = 0; i < disallowed.length; i++) {
    if (!disallowed[i]) {
        tmpCnd.push(i + 1);
    }
}
candidates.push(tmpCnd);
```

In the main step all cells of the empty-list are iterated over and filled.
Each iteration, a new candidates is checked by testing wether the field is still valid.
This is needed even though the list only contains numbers that were already checked, 
because the solution algorithm adds new values to the field and therefore
the numbers from the list might not be correct anymore.
For testing the field, it is sufficient to only validate the last entered candidate.
If the candidate is valid the next space can be filled, otherwise a
different combination needs to be tested.
It is important to keep track which combinations were already used.

In this implementation a loop is used which runs until all cells are filled.
The current combination is saved in the form of an additional array (`indices`) 
which keeps track of the currently used index of every candidate for every empty cell (space).
Each time an invalid solution is found, the current cell value is replaced by the next candidate
and the index is increased. This keeps the main loop running. 
Should a value in the `indices` array be greater than the max amount of candidates for that cell,
the current index is reset to `0` and the previous index is increased.
Now the values of the cells are modified according to the new indices.
This allows for testing all combinations while discarding a combination as soon as the first
invalid value is found. 

This algorithm is inspired by counting with binary numbers:

- 000
- 001
- 010
- 011
- 100
- 110
- 111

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

## Example

This example shows the use of the algorithm on a sudoku after filling the diagonal 3x3 boxes:
The `x` marks the first occurence of an `hard-reset`, the example is only shown up until that point.

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
|   |   |   | 9 | 6 | 3 |   |   |   |
|   |   |   | 4 | 8 | 1 |   |   |   |
|   |   |   | 2 | 7 | 5 |   |   |   |
|   |   |   |   |   |   | 8 | 7 | 5 |
|   | x |   |   |   |   | 1 | 2 | 3 |
|   |   |   |   |   |   | 4 | 9 | 6 |

The spaces array looks like this:
Each row has 6 empty fields.

```
spaces = [
   [3, 0], [4, 0], [5, 0], [6, 0], [7, 0], [8, 0], 
   [3, 1], [4, 1], [5, 1], [6, 1], [7, 1], [8, 1], 
   [3, 2], [4, 2], [5, 2], [6, 2], [7, 2], [8, 2],

   [0, 3], [1, 3], [2, 3], [6, 3], [7, 3], [8, 3], 
   [0, 4], [1, 4], [2, 4], [6, 4], [7, 4], [8, 4], 
   [0, 5], [1, 5], [2, 5], [6, 5], [7, 5], [8, 5], 

   [0, 6], [1, 6], [2, 6], [3, 6], [4, 6], [5, 6],
   [0, 7], [1, 7], [2, 7], [3, 7], [4, 7], [5, 7],
   [0, 8], [1, 8], [2, 8], [3, 8], [4, 8], [5, 8],
]
```

The partial candidates array:
Each cell has at least three possible options.

```
candidates = [
   [, , ], [, , ], [, , ], [, , ], [, , ], [, , ],
   [, , ], [, , ], [, , ], [, , ], [, , ], [, , ],
   [, , ], [, , ], [, , ], [, , ], [, , ], [, , ],
   [ 2, 7, 8], [ 1, 4, 5, 7], [, , ], [, , ], [, , ], [, , ],
   [ 2, 3, 6, 7, 9], [ 5, 6, 7, 9], [, , ], [, , ], [, , ], [, , ],
   [ 3, 6, 8, 9], [ 1, 4, 6, 9], [, , ], [, , ], [, , ], [, , ],
   [ 2, 3, 6, 9], [ 1, 4, 6, 9], [, , ], [, , ], [, , ], [, , ],
   [ 6, 7, 8, 9], [ 4, 5, 6, 7, 9], [, , ], [, , ], [, , ], [, , ],
   [ 2, 3, 7, 8], [, , ], [, , ], [, , ], [, , ], [, , ],
]
```

The candidate indices array does only contain zeros:

```
% Index array with a 0 for every empty cell (54 in this example)
indices = [0, 0, 0, ..., 0, 0]
```

Now the main loop starts:

<table>
<tr> 
    <th>idx: 0, value: 2 => ok</th> 
    <th>idx: 1, value: 2 => error</th> 
    <th>idx: 1, value: 3 => ok</th> 
</tr>
<tr><td>

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 |   |   | 9 | 6 | 3 |   |   |   |
|   |   |   | 4 | 8 | 1 |   |   |   |
|   |   |   | 2 | 7 | 5 |   |   |   |
|   |   |   |   |   |   | 8 | 7 | 5 |
|   | x |   |   |   |   | 1 | 2 | 3 |
|   |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

reset: indices[idx]++

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 |   |   | 9 | 6 | 3 |   |   |   |
| 2 |   |   | 4 | 8 | 1 |   |   |   |
|   |   |   | 2 | 7 | 5 |   |   |   |
|   |   |   |   |   |   | 8 | 7 | 5 |
|   | x |   |   |   |   | 1 | 2 | 3 |
|   |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 |   |   | 9 | 6 | 3 |   |   |   |
| 3 |   |   | 4 | 8 | 1 |   |   |   |
|   |   |   | 2 | 7 | 5 |   |   |   |
|   |   |   |   |   |   | 8 | 7 | 5 |
|   | x |   |   |   |   | 1 | 2 | 3 |
|   |   |   |   |   |   | 4 | 9 | 6 |

</td></tr> 

</table>

************************************

<table>
<tr> 
    <th>idx: 2, value: 3 => error</th> 
    <th>idx: 2, value: 6 => ok</th> 
    <th>idx: 3, value: 2 => error</th> 
</tr>
<tr><td>

reset: indices[idx]++

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 |   |   | 9 | 6 | 3 |   |   |   |
| 3 |   |   | 4 | 8 | 1 |   |   |   |
| 3 |   |   | 2 | 7 | 5 |   |   |   |
|   |   |   |   |   |   | 8 | 7 | 5 |
|   | x |   |   |   |   | 1 | 2 | 3 |
|   |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 |   |   | 9 | 6 | 3 |   |   |   |
| 3 |   |   | 4 | 8 | 1 |   |   |   |
| 6 |   |   | 2 | 7 | 5 |   |   |   |
|   |   |   |   |   |   | 8 | 7 | 5 |
|   | x |   |   |   |   | 1 | 2 | 3 |
|   |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

reset: indices[idx]++

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 |   |   | 9 | 6 | 3 |   |   |   |
| 3 |   |   | 4 | 8 | 1 |   |   |   |
| 6 |   |   | 2 | 7 | 5 |   |   |   |
| 2 |   |   |   |   |   | 8 | 7 | 5 |
|   | x |   |   |   |   | 1 | 2 | 3 |
|   |   |   |   |   |   | 4 | 9 | 6 |

</td></tr> 

</table>

************************************

<table>
<tr> 
    <th>idx: 3, value: 3 => error</th> 
    <th>idx: 3, value: 6 => error</th> 
    <th>idx: 3, value: 9 => ok</th> 
</tr>
<tr><td>

reset: indices[idx]++

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 |   |   | 9 | 6 | 3 |   |   |   |
| 3 |   |   | 4 | 8 | 1 |   |   |   |
| 6 |   |   | 2 | 7 | 5 |   |   |   |
| 3 |   |   |   |   |   | 8 | 7 | 5 |
|   | x |   |   |   |   | 1 | 2 | 3 |
|   |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

reset: indices[idx]++

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 |   |   | 9 | 6 | 3 |   |   |   |
| 3 |   |   | 4 | 8 | 1 |   |   |   |
| 6 |   |   | 2 | 7 | 5 |   |   |   |
| 6 |   |   |   |   |   | 8 | 7 | 5 |
|   | x |   |   |   |   | 1 | 2 | 3 |
|   |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 |   |   | 9 | 6 | 3 |   |   |   |
| 3 |   |   | 4 | 8 | 1 |   |   |   |
| 6 |   |   | 2 | 7 | 5 |   |   |   |
| 9 |   |   |   |   |   | 8 | 7 | 5 |
|   | x |   |   |   |   | 1 | 2 | 3 |
|   |   |   |   |   |   | 4 | 9 | 6 |

</td></tr> 

</table>


************************************

<table>
<tr> 
    <th>idx: 4, value: 6 => error</th> 
    <th>idx: 4, value: 7 => ok</th> 
    <th>idx: 5, value: 2 => error</th> 
</tr>
<tr><td>

reset: indices[idx]++

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 |   |   | 9 | 6 | 3 |   |   |   |
| 3 |   |   | 4 | 8 | 1 |   |   |   |
| 6 |   |   | 2 | 7 | 5 |   |   |   |
| 9 |   |   |   |   |   | 8 | 7 | 5 |
| 6 | x |   |   |   |   | 1 | 2 | 3 |
|   |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 |   |   | 9 | 6 | 3 |   |   |   |
| 3 |   |   | 4 | 8 | 1 |   |   |   |
| 6 |   |   | 2 | 7 | 5 |   |   |   |
| 9 |   |   |   |   |   | 8 | 7 | 5 |
| 7 | x |   |   |   |   | 1 | 2 | 3 |
|   |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

reset: indices[idx]++

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 |   |   | 9 | 6 | 3 |   |   |   |
| 3 |   |   | 4 | 8 | 1 |   |   |   |
| 6 |   |   | 2 | 7 | 5 |   |   |   |
| 9 |   |   |   |   |   | 8 | 7 | 5 |
| 7 | x |   |   |   |   | 1 | 2 | 3 |
| 2 |   |   |   |   |   | 4 | 9 | 6 |

</td></tr> 

</table>

************************************

<table>
<tr> 
    <th>idx: 5, value: 3 => error</th> 
    <th>idx: 5, value: 7 => error</th> 
    <th>idx: 5, value: 8 => ok</th> 
</tr>
<tr><td>

reset: indices[idx]++

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 |   |   | 9 | 6 | 3 |   |   |   |
| 3 |   |   | 4 | 8 | 1 |   |   |   |
| 6 |   |   | 2 | 7 | 5 |   |   |   |
| 9 |   |   |   |   |   | 8 | 7 | 5 |
| 7 | x |   |   |   |   | 1 | 2 | 3 |
| 3 |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

reset: indices[idx]++

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 |   |   | 9 | 6 | 3 |   |   |   |
| 3 |   |   | 4 | 8 | 1 |   |   |   |
| 6 |   |   | 2 | 7 | 5 |   |   |   |
| 9 |   |   |   |   |   | 8 | 7 | 5 |
| 7 | x |   |   |   |   | 1 | 2 | 3 |
| 7 |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 |   |   | 9 | 6 | 3 |   |   |   |
| 3 |   |   | 4 | 8 | 1 |   |   |   |
| 6 |   |   | 2 | 7 | 5 |   |   |   |
| 9 |   |   |   |   |   | 8 | 7 | 5 |
| 7 | x |   |   |   |   | 1 | 2 | 3 |
| 8 |   |   |   |   |   | 4 | 9 | 6 |

</td></tr> 

</table>

************************************

<table>
<tr> 
    <th>idx: 6, value: 1 => ok</th> 
    <th>idx: 7, value: 5 => ok</th> 
    <th>idx: 8, value: 1 => error</th> 
</tr>
<tr><td>

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 | 1 |   | 9 | 6 | 3 |   |   |   |
| 3 |   |   | 4 | 8 | 1 |   |   |   |
| 6 |   |   | 2 | 7 | 5 |   |   |   |
| 9 |   |   |   |   |   | 8 | 7 | 5 |
| 7 | x |   |   |   |   | 1 | 2 | 3 |
| 8 |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 | 1 |   | 9 | 6 | 3 |   |   |   |
| 3 | 5 |   | 4 | 8 | 1 |   |   |   |
| 6 |   |   | 2 | 7 | 5 |   |   |   |
| 9 |   |   |   |   |   | 8 | 7 | 5 |
| 7 | x |   |   |   |   | 1 | 2 | 3 |
| 8 |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

reset: indices[idx]++

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 | 1 |   | 9 | 6 | 3 |   |   |   |
| 3 | 5 |   | 4 | 8 | 1 |   |   |   |
| 6 | 1 |   | 2 | 7 | 5 |   |   |   |
| 9 |   |   |   |   |   | 8 | 7 | 5 |
| 7 | x |   |   |   |   | 1 | 2 | 3 |
| 8 |   |   |   |   |   | 4 | 9 | 6 |

</td></tr> 

</table>

************************************

<table>
<tr> 
    <th>idx: 8, value: 4 => ok</th> 
    <th>idx: 9, value: 1 => error</th> 
    <th>idx: 9, value: 4 => error</th> 
</tr>
<tr><td>

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 | 1 |   | 9 | 6 | 3 |   |   |   |
| 3 | 5 |   | 4 | 8 | 1 |   |   |   |
| 6 | 4 |   | 2 | 7 | 5 |   |   |   |
| 9 |   |   |   |   |   | 8 | 7 | 5 |
| 7 | x |   |   |   |   | 1 | 2 | 3 |
| 8 |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

reset: indices[idx]++

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 | 1 |   | 9 | 6 | 3 |   |   |   |
| 3 | 5 |   | 4 | 8 | 1 |   |   |   |
| 6 | 4 |   | 2 | 7 | 5 |   |   |   |
| 9 | 1 |   |   |   |   | 8 | 7 | 5 |
| 7 | x |   |   |   |   | 1 | 2 | 3 |
| 8 |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

reset: indices[idx]++

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 | 1 |   | 9 | 6 | 3 |   |   |   |
| 3 | 5 |   | 4 | 8 | 1 |   |   |   |
| 6 | 4 |   | 2 | 7 | 5 |   |   |   |
| 9 | 4 |   |   |   |   | 8 | 7 | 5 |
| 7 | x |   |   |   |   | 1 | 2 | 3 |
| 8 |   |   |   |   |   | 4 | 9 | 6 |

</td></tr> 

</table>

************************************

<table>
<tr> 
    <th>idx: 9, value: 6 => ok</th> 
    <th>idx: 10, value: 4 => error</th> 
    <th>idx: 10, value: 5 => error</th> 
</tr>
<tr><td>

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 | 1 |   | 9 | 6 | 3 |   |   |   |
| 3 | 5 |   | 4 | 8 | 1 |   |   |   |
| 6 | 4 |   | 2 | 7 | 5 |   |   |   |
| 9 | 6 |   |   |   |   | 8 | 7 | 5 |
| 7 | x |   |   |   |   | 1 | 2 | 3 |
| 8 |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

reset: indices[idx]++

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 | 1 |   | 9 | 6 | 3 |   |   |   |
| 3 | 5 |   | 4 | 8 | 1 |   |   |   |
| 6 | 4 |   | 2 | 7 | 5 |   |   |   |
| 9 | 6 |   |   |   |   | 8 | 7 | 5 |
| 7 | 4 |   |   |   |   | 1 | 2 | 3 |
| 8 |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

reset: indices[idx]++

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 | 1 |   | 9 | 6 | 3 |   |   |   |
| 3 | 5 |   | 4 | 8 | 1 |   |   |   |
| 6 | 4 |   | 2 | 7 | 5 |   |   |   |
| 9 | 6 |   |   |   |   | 8 | 7 | 5 |
| 7 | 5 |   |   |   |   | 1 | 2 | 3 |
| 8 |   |   |   |   |   | 4 | 9 | 6 |

</td></tr> 

</table>

************************************

<table>
<tr> 
    <th>idx: 10, value: 6 => error</th> 
    <th>idx: 10, value: 7 => error</th> 
    <th>idx: 10, value: 9 => error</th> 
</tr>
<tr><td>

reset: indices[idx]++

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 | 1 |   | 9 | 6 | 3 |   |   |   |
| 3 | 5 |   | 4 | 8 | 1 |   |   |   |
| 6 | 4 |   | 2 | 7 | 5 |   |   |   |
| 9 | 6 |   |   |   |   | 8 | 7 | 5 |
| 7 | 6 |   |   |   |   | 1 | 2 | 3 |
| 8 |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

reset: indices[idx]++

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 | 1 |   | 9 | 6 | 3 |   |   |   |
| 3 | 5 |   | 4 | 8 | 1 |   |   |   |
| 6 | 4 |   | 2 | 7 | 5 |   |   |   |
| 9 | 6 |   |   |   |   | 8 | 7 | 5 |
| 7 | 7 |   |   |   |   | 1 | 2 | 3 |
| 8 |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

candidates limit reached: hard reset
- indices[idx - 1]++
- indices[idx] = 0

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 | 1 |   | 9 | 6 | 3 |   |   |   |
| 3 | 5 |   | 4 | 8 | 1 |   |   |   |
| 6 | 4 |   | 2 | 7 | 5 |   |   |   |
| 9 | 6 |   |   |   |   | 8 | 7 | 5 |
| 7 | 9 |   |   |   |   | 1 | 2 | 3 |
| 8 |   |   |   |   |   | 4 | 9 | 6 |

</td></tr> 

</table>

************************************

<table>
<tr> 
    <th>idx: 9, value: 9 => error</th> 
    <th>idx: 8, value: 6 => error</th> 
    <th>idx: 8, value: 9 => ok</th> 
</tr>
<tr><td>

candidates limit reached: hard reset
- indices[idx - 1]++
- indices[idx] = 0

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 | 1 |   | 9 | 6 | 3 |   |   |   |
| 3 | 5 |   | 4 | 8 | 1 |   |   |   |
| 6 | 4 |   | 2 | 7 | 5 |   |   |   |
| 9 | 9 |   |   |   |   | 8 | 7 | 5 |
| 7 |   |   |   |   |   | 1 | 2 | 3 |
| 8 |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

reset: indices[idx]++

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 | 1 |   | 9 | 6 | 3 |   |   |   |
| 3 | 5 |   | 4 | 8 | 1 |   |   |   |
| 6 | 6 |   | 2 | 7 | 5 |   |   |   |
| 9 |   |   |   |   |   | 8 | 7 | 5 |
| 7 |   |   |   |   |   | 1 | 2 | 3 |
| 8 |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 | 1 |   | 9 | 6 | 3 |   |   |   |
| 3 | 5 |   | 4 | 8 | 1 |   |   |   |
| 6 | 9 |   | 2 | 7 | 5 |   |   |   |
| 9 |   |   |   |   |   | 8 | 7 | 5 |
| 7 |   |   |   |   |   | 1 | 2 | 3 |
| 8 |   |   |   |   |   | 4 | 9 | 6 |

</td></tr> 

</table>

************************************

<table>
<tr> 
    <th>idx: 9, value: 1 => error</th> 
    <th>idx: 9, value: 4 => ok</th> 
    <th>idx: 10, value: 4 => error</th> 
</tr>
<tr><td>

reset: indices[idx]++

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 | 1 |   | 9 | 6 | 3 |   |   |   |
| 3 | 5 |   | 4 | 8 | 1 |   |   |   |
| 6 | 9 |   | 2 | 7 | 5 |   |   |   |
| 9 | 1 |   |   |   |   | 8 | 7 | 5 |
| 7 |   |   |   |   |   | 1 | 2 | 3 |
| 8 |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 | 1 |   | 9 | 6 | 3 |   |   |   |
| 3 | 5 |   | 4 | 8 | 1 |   |   |   |
| 6 | 9 |   | 2 | 7 | 5 |   |   |   |
| 9 | 4 |   |   |   |   | 8 | 7 | 5 |
| 7 |   |   |   |   |   | 1 | 2 | 3 |
| 8 |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

reset: indices[idx]++

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 | 1 |   | 9 | 6 | 3 |   |   |   |
| 3 | 5 |   | 4 | 8 | 1 |   |   |   |
| 6 | 9 |   | 2 | 7 | 5 |   |   |   |
| 9 | 4 |   |   |   |   | 8 | 7 | 5 |
| 7 | 4 |   |   |   |   | 1 | 2 | 3 |
| 8 |   |   |   |   |   | 4 | 9 | 6 |

</td></tr> 

</table>

************************************

<table>
<tr> 
    <th>idx: 10, value: 5 => error</th> 
    <th>idx: 10, value: 6 => ok</th> 
</tr>
<tr><td>

reset: indices[idx]++

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 | 1 |   | 9 | 6 | 3 |   |   |   |
| 3 | 5 |   | 4 | 8 | 1 |   |   |   |
| 6 | 9 |   | 2 | 7 | 5 |   |   |   |
| 9 | 4 |   |   |   |   | 8 | 7 | 5 |
| 7 | 5 |   |   |   |   | 1 | 2 | 3 |
| 8 |   |   |   |   |   | 4 | 9 | 6 |

</td><td>

reset: indices[idx]++

| 4 | 8 | 6 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 7 |   |   |   |   |   |   |
| 5 | 3 | 9 |   |   |   |   |   |   |
| 2 | 1 |   | 9 | 6 | 3 |   |   |   |
| 3 | 5 |   | 4 | 8 | 1 |   |   |   |
| 6 | 9 |   | 2 | 7 | 5 |   |   |   |
| 9 | 4 |   |   |   |   | 8 | 7 | 5 |
| 7 | 6 |   |   |   |   | 1 | 2 | 3 |
| 8 |   |   |   |   |   | 4 | 9 | 6 |

</td></tr> 

</table>

After this step the algorithm continues. The example shows every situation that can occur:
- the number is valid and the iteration continues
- the number is not valid a different number for this cell is chosen
- the number is not valid and there are no further candidates, then the previous cell is altered