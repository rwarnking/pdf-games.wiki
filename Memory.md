<p align="center">
  <img src="https://github.com/rwarnking/pdf-games/blob/main/docs/images/memory.gif" width="50%"/>
</p>

# Game Rules

In this game multiple players compete to find the most pairs of matching cards.
Each pair consists of two cards with the same symbol.
At the beginning, all cards are hidden and each player can reveal two of them when it is their turn.
After the reveal both are hidden again if they do not match or they are removed if they do.
In that case the revealing player gets another turn.
The game ends when all pairs were found.
[more](https://en.wikipedia.org/wiki/Concentration_(card_game))

# Options
The game can be restarted at any point and each field can be clicked on to select it. Other than that, the points of each player are shown.

# Implementation Details

This section contains details on how the main functionalities were implemented.

## Initialisation And Restart

A simple 2D array for the field is needed.
To improve the visual quality, this implementation uses UTF-8 instead of
ASCII symbols. This is done by using a predefining array of hexcodes for selected symbols.

OBACHT: Only a few UTF-8 symbol codes work!

```
% Symbol array
const MEMORY_SYMBOLS = [
    0x260E, % telefon
    0x261E, % hand white
    0x261B, % hand black
    0x263B, % smilie
    0x266B, % note
    0x2702, % scissors
    0x2712, % pencil
    0x2706, % telefon2
    0x2707, % video
    0x2708, % plane
    0x2709, % mail
    0x2756, % diamond
    0x271F, % cross
];
```

These can then be written to the field value:
```
field.value = String.fromCharCode(PLAYER_SYMBOLS[0]);
```

The symbols then need to be randomly distributed in the field.
First every symbol is pushed to a list twice.
Afterwards, this list is used to randomly select one of these entries, remove it and push it to the field
together with an indicator wether this slot was already removed.

```
% Create an array that contains all symbols twice
var symbols = [];
for (var i = 0; i < MAX_PAIRS; i++) {
    symbols.push(String.fromCharCode(MEMORY_SYMBOLS[i]));
    symbols.push(String.fromCharCode(MEMORY_SYMBOLS[i]));
}

% Create the field by removing one element for each slot
for (var row = 0; row < FIELD_HEIGHT; row++) {
    var tmp = new Array();
    for (var column = 0; column < FIELD_WIDTH; column++) {
        var rnd = getRandomInt(symbols.length);
        var elem = symbols[rnd];
        symbols.splice(rnd, 1);
        % UTF8 symbol and is the field removed
        tmp.push([elem, false]);
    }
    complField.push(tmp);
}
```

## Reveal A Slot

This functionality represents the revelation of one slot at a given position `x-y`,

The implementation needs to save the current state. These states can be:
1. Currently no card/slot selected
2. Currently one card/slot selected
3. Currently two cards/slots selected

Dependent on this state the action will differ.
If no card was selected, nothing should happen besides saving the current position that was clicked on as the first card.
```
lastField = [x, y];
```
If one cards is already selected and the current one is different (`lastField[0] != x || lastField[1] != y`) save both positions:
```
beforeLastField = lastField;
lastField = [x, y];
```
and check wether the cards match:
```
var match = complField[lastField[1]][lastField[0]][0] == complField[beforeLastField[1]][beforeLastField[0]][0]
```
If they do, increment the point counter of the current player, otherwise advance the player.

The last possible case is when there are already two cards selected. This case is needed so the cards can be removed after they were matched,
but are not removed before every player was able to see that they match. Furthermore, this case can be used to determine 
whether the game is over, using a counter of found pairs and comparing that to the maximum number of pairs that can be found.

OBACHT: If the card was already removed, none of these things should happen.
