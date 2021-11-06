# Game of life

<p align="center">
  <img src="docs/images/gameoflife.png" width="47%"/>
</p>

Conway's game of life is a cellular automaton.
After the initial input, the application will run by itself and without further interaction.
Depending on its current state, the field will evolve based on certain rules.
[more](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life)

## Rules
Every cell can either be ```DEAD``` or ```ALIVE```.
The rules use the state of the neighbourhood of a cell to determine the state of the cell in the next step.
There are four rules:
- Any ```ALIVE``` cell with fewer than two ```ALIVE``` neighbours becomes a ```DEAD``` cell (underpopulation).
- Any ```ALIVE``` cell with two or three ```ALIVE``` neighbours stays ```ALIVE```.
- Any ```ALIVE``` cell with more than three ```ALIVE``` neighbours becomes a ```DEAD``` cell (overpopulation).
- Any ```DEAD``` cell with exactly three ```ALIVE``` neighbours becomes an ```ALIVE``` cell (reproduction).
- All other cells stay ```DEAD```

## Options

The GUI allows for different options to be selected:
- Add a Shape
- Fill field randomly with percentage
- Clear the field
- Start/Pause animation
- Next step

### [Shapes](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life#Examples_of_patterns)

Via the GUI there are multiple shapes that can be added to the field. These are called:
- One (A single cell)
- Still lifes
  - [Block](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life#/media/File:Game_of_life_block_with_border.svg)
  - [Beehive](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life#/media/File:Game_of_life_beehive.svg)
  - [Loaf](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life#/media/File:Game_of_life_loaf.svg)
  - [Boat](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life#/media/File:Game_of_life_boat.svg)
  - [Tub](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life#/media/File:Game_of_life_flower.svg)
- Oscillators
  - [Blinker](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life#/media/File:Game_of_life_blinker.gif)
  - [Toad](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life#/media/File:Game_of_life_toad.gif)
  - [Beacon](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life#/media/File:Game_of_life_beacon.gif)
  - [Pulsar](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life#/media/File:Game_of_life_pulsar.gif)
  - [Pentadecathlon](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life#/media/File:I-Column.gif)
- Spaceships
  - [Glider](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life#/media/File:Game_of_life_animated_glider.gif)
  - [Light-weight spaceship](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life#/media/File:Game_of_life_animated_LWSS.gif)
  - [Middle-weight spaceship](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life#/media/File:Animated_Mwss.gif)
  - [Heavy-weight spaceship](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life#/media/File:Animated_Hwss.gif)

OBACHT: The current implementation adds the shape with the left top box position at cursor position.

## Implementation details

This section contains details on how the main functionalities were implemented.

### Swap chain

Since the complete field needs to be updated each frame a swap chain consisting of two arrays is used.
Each frame, the complete array is transfered to the current other array using the game rules. 

```
var complField1 = new Array();
var complField2 = new Array();
```

Both need to be initialised and cleared. A variable keeping track of which array is the current one is also needed (```fieldIdx```).
Furthermore it is important to remember that the complete field needs to be redrawn every frame since every cell could have changed.

### Rule test

Each frame, every cell in the field must be tested corresponding to the game rules.

```
% Select the cell x-y of the current field
if (fieldIdx == 1) {
    state = complField2[y][x];
} else {
    state = complField1[y][x];
}

% Get the number of neighbours for the cell x-y
var n = getNeighbourCount(x, y);
% Rules for when a cell is dead or alive
if (state == DEAD && n == 3) {
    % Repopulation
    result = ALIVE;
} else if (state == ALIVE) {
    if (n < 2) {
        % Underpopulation
        result = DEAD;
    } else if (n == 2 || n == 3) {
        result = ALIVE;
    } else {
        % Overpopulation
        result = DEAD;
    }
} else {
    result = DEAD;
}

% Assign the value to cell x-y of the next field
if (fieldIdx == 1) {
    complField1[y][x] = result;
} else {
    complField2[y][x] = result;
}
```


