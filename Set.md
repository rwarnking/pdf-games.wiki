<p align="center">
  <img src="https://github.com/rwarnking/pdf-games/blob/main/docs/images/set.gif" width="50%"/>
</p>

# Game Rules

In this game you are shown a selection from 81 cards with symbols on them.
It is your job to find a so called set, containing three cards, where each attribute
is either the same or different for each card. If a set is found, the cards are removed from 
the field and the empty spaces are refilled on request. 
The game is over when no further sets are available in the remaining cards. The player with the most sets wins.
[more](https://en.wikipedia.org/wiki/Set_(card_game))

# Options
The GUI has the following options:
- restart: Restarts the game
- select player: Select the player that claims to have found a set
- hint: Reveal the index (`x-y`) of one card which is part of a set
- refill: Refills removed card slots or the complete field if none are missing

# Implementation Details

This section contains details on how the main functionalities were implemented.

## Initialization, Restart and Refill

The first step is to create a list of all cards in the game.
There are four attributes for each card, each of which has three possible options.
Using loops, each combination can be pushed into a list.
Furthermore, it is important to save the unused indices.

```
% Create all card combinations and indices
var idx = 0;
for (var s = 0; s < SYMBOLS.length; s++) {
    for (var c = 0; c < COLORS.length; c++) {
        for (var a = 0; a < APPEARANCES; a++) {
            for (var n = 1; n <= NUMBER; n++) {
                cardList.push([s, c, a, n]);
                unusedCards.push(idx++);
            }
        }
    }
}
```

Afterwards, for each of the shown cards an index is randomly chosen from `unusedCards`.
This index is used to selected the card value and the card is removed subsequently.
OBACHT: The `cardList` is not changed.

```
% Get random element from the cardList and remove the card afterwards
var rnd = getRandomInt(unusedCards.length);
zArr.push(unusedCards[rnd]);
unusedCards.splice(rnd, 1);
```

When restarting the game, only the `unusedCards` list is reset by readding all indices, 
the `cardList` is just reused.

The refill function uses the current `unusedCards` list to select further cards but only
from the set of cards that were not already chosen once.

## Select Card

There are two senarios that need to be differentiated:
- Less than 3 cards are selected
- 3 cards are selected

In the first one, it is only necessary to save the new card after checking that it is not already selected.
The second sceario requires checking if there is a set. Should that be the case, then
these cards need to be removed and a gameover check needs to be performed.

```
if (isSet(lastSelections)) {
    % Clear the fields
    for (var i = 0; i < lastSelections.length; i++) {
        clear(lastSelections[i][0], lastSelections[i][1]);
    }

    if (gameOverCheck()) {
        gameover = true;
    }
}
```

## Do Cards Form A Set

This test should check whether the three selected cards form a valid set.
Therefore, the indices of all three cards need to be accessed.

```
var idx1 = complField[positions[0][1]][positions[0][0]];
var idx2 = complField[positions[1][1]][positions[1][0]];
var idx3 = complField[positions[2][1]][positions[2][0]];
```

For each attribute, a check is run to see if they are either identical or completly different.
For example:
```
% Symbol
var i1S = cardList[idx1][SYM_P];
var i2S = cardList[idx2][SYM_P];
var i3S = cardList[idx3][SYM_P];

var symbEqual = i1S == i2S && i2S == i3S;
var symbUnequal = i1S != i2S && i2S != i3S && i1S != i3S;
``` 

Concatenating all attribute conditions results in one operation that specifies if it is a set or not:
```
(symbEqual || symbUnequal) &&
(colEqual || colUnequal) &&
(appEqual || appUnequal) &&
(numEqual || numUnequal)
```

## Hint

To display a hint, it is necessary to know if there is a set in the given cards and if so which cards are in it.
Therefore, all combinations of three cards given the 4x4 cards on the field need to be tested. 
This is done by iterating over each card from one of the first three cards to the last three cards.
Each time, it is checked whether the current selection is a set.

```
% Actuall search for a set in the given cards
var posArray = [[], [], []];
var cardCount = FIELD_WIDTH * FIELD_HEIGHT;
for (var e1 = 0; e1 < cardCount - 2; e1++) {
    for (var e2 = e1 + 1; e2 < cardCount - 1; e2++) {
        for (var e3 = e2 + 1; e3 < cardCount; e3++) {
            % Reassign
            posArray[0] = [e1 \% FIELD_WIDTH, Math.floor(e1 / FIELD_WIDTH)];
            posArray[1] = [e2 \% FIELD_WIDTH, Math.floor(e2 / FIELD_WIDTH)];
            posArray[2] = [e3 \% FIELD_WIDTH, Math.floor(e3 / FIELD_WIDTH)];

            if (isSet(posArray)) {
                return;
            }
        }
    }
}
```

## Game Over Condition

The game over check is very similar to the [Hint](https://github.com/rwarnking/pdf-games/wiki/Set#Hint) condition,
since it also needs to check whether a set is available. But instead of just checking the cards on the table,
all cards need to be checked also including those that were not yet chosen. 

To simplify the implementation, the field is adjusted:
Since it would be impractical to replace cards on the field with unchosen cards or access the card array via the index,
the size of the field is temporarily increased to allow for the missing cards to be added to the field.
Afterwards the same algorithm as for the [Hint](https://github.com/rwarnking/pdf-games/wiki/Set#Hint) can be used.

OBACHT: The added rows need to be removed after the check and the `unusedCards` list must not be altered.

To improve the computational complexety a hard condition is added, in which no test to find a set needs to be performed,
since it is impossible for a remaining card count greater than 20 to not contain a set. [details](https://en.wikipedia.org/wiki/Set_(card_game)#Basic_combinatorics_of_Set)

```
% The max possible amount of cards without a set is 20
if (unusedCards.length + count > 20) {
    return false;
}
```
