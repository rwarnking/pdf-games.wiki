# Tetris

<p align="center">
  <img src="docs/images/tetris.png" width="47%"/>
</p>

## Game rules

Tetris is a puzzle game where you get stones of a specific shape.
These must be placed in such a manner that they build a complete line.
A line will be removed to make space for more stones. 
With increasing amount of removed lines the gamespeed will increase. 
When the top of the field is reached the game is over.
[more](https://en.wikipedia.org/wiki/Tetris)

## Options

The game can be restated at any point via the gui.
Furthermore there are buttons to move the current stone:
- left
- right
- rotate left
- rotate right
- one down
- full down

Moving the stone is also possible by keyboard input pressing the keys:
- a
- d
- s
- q
- e
- space

## Implementation details

This section contains details on how the main functionalities were implemented.

### Initialisation

To save the field a simple 2D array is sufficient. It is initialised as ```EMPTY``` (0).
All possible shapes of the stones are saved in an array, these shapes in itself 
are also arrays that contain all positions which they whould occupy after spawning,
using the ```FIELD_WIDTH``` as paramenter for the ```x``` dimension.

Example for the ```T``` shape:
```
new Array(
    new Array(HALF_FIELD_WIDTH - 1, 0),
    new Array(HALF_FIELD_WIDTH, 0),
    new Array(HALF_FIELD_WIDTH, 1),
    new Array(HALF_FIELD_WIDTH + 1, 0)
)
```

When a stone is spawned the corresponding shape array is copied, so it can be modified.
This is needed to allow for position changed for example when the ```y``` position should change.

```
% Random shape
var stoneIdx = Math.floor(Math.random() * STONES.length);
for (var i = 0; i < STONES[stoneIdx].length; i++) {
    stone[i] = STONES[stoneIdx][i].slice();
}
```

Each stone has also a randomised color, which is added to the field when the stone should be drawn.
For that the positions in from the current stone array are read.

```
% Set the stone
for (var pice = 0; pice < stone.length; pice++) {
    var x = stone[pice][0];
    var y = stone[pice][1];
    complField[y][x] = stoneColor;
}
```

OBACHT: This implementation also allows for easy removal of the current stone.

### Animation

Since this game is a realtime game with constantly moving parts and continuos input 
an animation is needed. This means that all x milliseconds the application need to
update the application, by in this case calling the main loop.

This is done by using the interval functionality of javascript:

```
% Start the animation interval
var run = app.setInterval("runAll()", 20);
```

OBACHT: The interval can be cancelled via the run variable, but since
the game does restart after a loss and in generell does not pause the 
loop needs to continue infinitely.

### Main loop

The main loop has to update the whole game and check what actions need to be taken.
First the game needs to check for input, afterwards the field is updated keeping the input in mind. 

If there is a current stone, the field is redrawn and the current stone is removed from the field.
Otherwise the stone is not removed, since it is now permanent part of the field and not the
current stone anymore.

Removing the current stone is necessary since the game checks the top most row of the gamefield for cells that are occupied,
if the current stone would be in that row it would trigger the game over even though the stone can 
still move downwards. A similar behaviour applies for the collision detection.
The game is instantly restarted after a game over.

The following code sample shows the structure again:

```
processInput();
updateField();
if (!shouldEmitStone) {
    drawAll();
    % Stone needs to be removed so the gameover detection does not
    % misinterpret the current stone as gamelosing.
    % This is also needed for collision detection.
    removeStone();
} else if (gameover()) {
    restart();
}
```

### Update field

This functions updates the field, which leads to the following tasks:
- test if current stone reached bottom
  - if true: remove full lines
  - if true: add stone permanently to field
  - if true: emit new stone at next loop
  - else: move stone down

### Stone movement

The movement of the stones is simple, if there is space to move the stone in the requested direction
move the position, otherwise ignore the input. This means a collision detection is needed.

```
% Move one down
if (!collidesOrHeight()) {
    for (pice = 0; pice < stone.length; pice++) {
        stone[pice][1]++;
    }
}
```

OBACHT: This detection should also test for out of bounds, meaning that it should not allow moving 
a stone if it would move out side of the specified field

Example function: 
```
function collidesOrOOB(x, y) {
    % Collides
    if (complField[y][x] > EMPTY) {
         return true;
    }
    % Out of bounds
    if (x < 0 || x >= FIELD_WIDTH || y < 0 || y >= FIELD_HEIGHT) {
        return true;
    }
    return false;
}
```

### Removing lines

To remove full lines it is needed to check the complete field for these,
but as soon as one cell is found that is ```EMPTY``` the next line can be processed.
If the last cell of a line is reached the line needs to be deleted and 
all lines above need to be shifted.

OBACHT: Since the top most line can not be replaced a new line must be pushed into the array.

```
% Example algorithm to clear all full lines
for (var y = FIELD_HEIGHT - 1; y >= 0; y--) {
    for (var x = 0; x < FIELD_WIDTH; x++) {
        % Line is not completly full
        if (complField[y][x] == EMPTY) {
            x = FIELD_WIDTH;
        }
        % Last field of line is reached and it is not empty
        else if (x == FIELD_WIDTH - 1 && complField[y][x] > EMPTY) {
            % Remove the line by shifting all the lines above one down
            for (var move_y = y; move_y > 0; move_y--) {
                complField[move_y] = complField[move_y - 1];
            }
            % Override the top line with a new one
            var tmp = new Array();
            for (var column = 0; column < FIELD_WIDTH; column++) {
                tmp.push(EMPTY);
            }
            complField[0] = tmp;
            % Adjust y such that the shifted line is also tested
            y++;
        }
    }
}
```

### Keyboard input

Since there are no dedicated functions like eventlistener for keypresses that are useable in
this type of javascript a works around is needed to implement similar behaviour.

The idea is to use multiple ```TextFields```. These allow the user to input custom text 
which can be accessed by ```this.getField("name").value;```
Unfortunately the input to these elements is only registered after the focus of the element 
is lost, before that the value can not be accessed. Therefore the program
needs to shift the focus every update to an other element by using ```this.getField("name").setFocus();```.
To guarantee that no inputs are lost the second element is also an ```TextField``` allowing to
switch the element from which the input is read.

Since the input can be a multicharacter string a loop is needed to process each character on its own:

```
% Process the input string
for (var i = 0; i < movementString.length; i++) {
    move(movementString.charAt(i));
}
```

OBACHT: After processing an input the ```TextField value``` should be reset to empty such that the 
input is only read once.