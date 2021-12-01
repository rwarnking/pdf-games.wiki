<p align="center">
  <img src="https://github.com/rwarnking/pdf-games/blob/main/docs/images/maumau.png" width="47%"/>
</p>

# Game Rules
Mau mau is a simple turnbased card game.
Each player gets a certain amount of cards with the goal 
of losing all of these.
A player can play a card if it is his or her turn, 
but the played card must fit on the currently shown card in the center.
To fit, a card must have either the same number or the same symbol.
If the player is not able to play a card another cards must be drawn.
Furthermore there are multiple special rules that can be enabled.

# Options

Besides restarting the game it is possible to customize the game and its rules.
Possible game adjustments are:
- The player count, the supported player number are 2, 3, 4
- The card count, each player can get between 4 and 8 cards.

It is possible to enable special rules for some cards,
possible rule adjustments are:
- enable 7: take two
- enable 8: skip player
- enable 9: all-rounder
- enable Jack: select color
- enable King: take four
- enable Ace: play another card
- enable Ace: skip player
- enable chaining: 7, 8, Jack, King (can be enabled separately)

# Implementation Details

This section contains details on how the main functionalities were implemented.

## Setup

Different from most of the other games this one has no predefined grid layout,
since there is only a set number of cards that need to be distributed.

### Create Card Fields

For each card a `readonly` `TextField` is generated.

```
% The playing cards
\xintFor* #1 in {\xintSeq{0}{\cards-1}} \do {%
    \TextField[name=card#1, width=1cm, height=1cm,%
        bordercolor=black, backgroundcolor=white, readonly=true, hidden%
    ]{}%
}%
```

When initializing the game each of these is connected to a callback which is triggered
by a `MouseUp` event. This event is used to register clicks on a card, allowing to select
them. 

### Placing Cards

Since the cards need to be placed on different positions inside the PDF depending 
on the current game state, information about the PDF coordinate system are needed.
For this the canvas dimensions and the card width are predefined:

```
const CARD_WIDTH = 20;
% upper-left x, upper-left y, lower-right x and lower-right y
const CANVAS_LTRB = [47.5, 765, 547.5, 256];
```

These are used to create positioning data for
- the stack
- the graveyard
- additional buttons
    - skip button
    - color buttons (four)
    - current color information field
- the four player positions for its cards

The following calculation is an example how the positioning data is acquired:

```
% Positions of player cards, left aligned
const PLAYER_POS = [
    [CANVAS_LTRB[LEFT] + CARD_WIDTH * 2.0, CANVAS_LTRB[BOT] + CARD_WIDTH],
    [CANVAS_LTRB[LEFT] + CARD_WIDTH, CANVAS_LTRB[BOT] + CARD_WIDTH * 2.0],
    [CANVAS_LTRB[LEFT] + CARD_WIDTH * 2.0, CANVAS_LTRB[TOP] - CARD_WIDTH],
    [CANVAS_LTRB[RIGHT] - CARD_WIDTH, CANVAS_LTRB[BOT] + CARD_WIDTH * 2.0]
];
```

Using this data the `rect` coordinates of each `TextField` can be adjusted at will.

OBACHT: It is important to note, that all cards are hidden in the beginning of the game
and as soon as they are on the graveyard but not the top card.

### Randomize Card Values

To finish setting up the cards represented by the `TextField`s they need to be filled with
the card values. For this all combinations of color and card symbol are created and 
pushed to an immutable array.

```
% Spades, clubs, hearts, diamonds
const CARD_COLORS = [
    String.fromCharCode(0x2660),
    String.fromCharCode(0x2663),
    String.fromCharCode(0x2665),
    String.fromCharCode(0x2666)
];

const CARD_VALUES = ["7", "8", "9", "10", "J", "Q", "K", "A"];
% A list of all cards, each being a combination of card color and value
const CARDS = [];
for (var col = 0; col < CARD_COLORS.length; col++) {
    for (var val = 0; val < CARD_VALUES.length; val++) {
        CARDS.push(CARD_VALUES[val] + CARD_COLORS[col]);
    }
}
```

This array is now used as reference allowing to just save an index of the card instead of
the card itself. Since at beginning of the games are on the stack all indices can be
randomly pushed to the array representing the stack.
Furthermore an array is created allowing for a quick check to whom a card 
belongs (`cardOwner`), since at startup not cards belong to any player all entries are 
set to `STACK`.

### Evaluate GUI

To gain information about the player and card count,
as well as the selected rules the GUI options are evaluated and saved.

```
var rules = {
    cb7: true,
    cb7chain: true,
    ...
};

% Copy rules to the gui by iterating all keys of the rules object
var cbKeys = Object.keys(rules);
for (var idx = 0; idx < cbKeys.length; idx++) {
    if (rules[cbKeys[idx]] == true) {
        var cb = this.getField(cbKeys[idx]);
        cb.checkThisBox(0);
    }
}
```

## Visualization

To increase fun while playing the game two mayor animation were added, these 
are describes in this section.

### Stack Animation

When starting the game a stack animation is started. The goal is to simulated a
pile cards that is created one card at the time.

For this an interval is used that reveals one card each iteration.
Using an index (`curCardIdx`) the program can keep track which card should be added 
next to the pile. When adding a card, it is revealed (`card.hidden = false;`) and the 
`rect` is altered:

```
card.rect = [
    STACK_POS[X] - CARD_WIDTH + offset[X],
    STACK_POS[Y] + CARD_WIDTH + offset[Y],
    STACK_POS[X] + CARD_WIDTH + offset[X],
    STACK_POS[Y] - CARD_WIDTH + offset[Y]
];
```

To simulate an uneven distribution an offset is added.

```
var offset = [-5 + getRandomInt(11), -5 + getRandomInt(11)];
```

Since the cards should not be visible when they are on the stack there value is 
cleared and the `fillcolor` is set to `BACK_COLOR`.

This is done until the `curCardIdx` drops below zero meaning all cards were processed
and the interval can be cleared.

OBACHT: When initializing the stack it needs to be differentiated between the game
just having begun and the game being in progress and only a reshuffling occurred.
This is because in the first case the card distribution interval needs to be triggered
(`initHandCards()`).

### Card Animation

The card animation moves a card either from the stack to the player position 
or from the player position to the graveyard. 

In both cases the positions are interpolated moving the `rect` to the target position.
The used interval is cleared when the target is reached.

Since the card animation needs some metadata an object is created (`cardAnim`) containing
information about start and target position as well as the card index and the state
of the animation (number between 1.0 and 0.0);

```
% Interpolate positions
var rect = [0, 0, 0, 0];
for (var i = 0; i < 4; i++) {
    rect[i] = Math.max(cardAnim.state, 0.0) * cardAnim.start[i] +
        (1.0 - Math.max(cardAnim.state, 0.0)) * cardAnim.goal[i];
}
card.rect = rect;
```

### Reveal and Hide Cards

There are different cases in which cards need to show (front) or not show (back) the
symbols of the current card, these are:
- Cards on the stack: back
- Top card on the graveyard: front
- Cards of current player: front
- Cards of all other players: back

This for example makes it necessary to open the top most cards of the stack at
game start and after shuffling the stack. Therefore the front of the card is drawn
and its `rect` is adjusted to be positioned at the graveyard location.

Furthermore the player card visuals need to be adjusted after each turn:
```
function showCurHidePrev() {
    % Show frontside (reveal)
    for (var c = 0; c < playerCards[curPlayer].length; c++) {
        drawCardFront(playerCards[curPlayer][c]);
    }
    % Show backside (hide)
    var prevPlayer = (curPlayer - gameState.direction + playerCount) \% playerCount;
    for (var c = 0; c < playerCards[prevPlayer].length; c++) {
        drawCardBack(playerCards[prevPlayer][c]);
    }
}
```

The correlated functions are `drawCardFront` and `drawCardBack`.
The first adjusting value, color and rotation.

```
var card = this.getField("card" + cardIdx);
card.fillColor = color.white;
card.value = CARDS[cardIdx];
card.rotation = rotations[cardOwner[cardIdx] + 2];
```

### Reorder Player Cards

Each time a player gets a new card this card needs to be added to his current hand
and all these cards need to be distributed evenly so the player can see 
and selected all its cards. 

In general the players are arranged such that each player gets one _side_ of the 
canvas (top, bot, left, right). At this side the player cards are lined up, allowing 
to calculate the positions at which each card should be, by 
dividing the side length by the number of cards and adding this length to the left
most position card index times.

Unfortunately the card size should not be fixed since this would either led to overlaps 
or unnecessarily small cards. For this the best card length is calculated beforehand.

```
% Calculate the space each card has, resulting in shrinking cards
% when the space does not allow to use the predefined card width
var perCardH = (CANVAS_HEIGHT - CARD_WIDTH * 4.0) / playerCards[pIdx].length;
var perCardW = (CANVAS_WIDTH - CARD_WIDTH * 4.0) / playerCards[pIdx].length;
var cardWidth = Math.min(CARD_WIDTH, perCardH * 0.5 - 2);
if (pIdx \% 2 == 0) {
    cardWidth = Math.min(CARD_WIDTH, perCardW * 0.5 - 2);
}
```

OBACHT: Dependent on which side the player got assigned the width either depends on the
`CANVAS_WIDTH` or the `CANVAS_HEIGHT`.

Having a dynamic `cardWidth` it is now possible to use the previous idea.

```
% Iterate all player cards
for (var c = 0; c < playerCards[pIdx].length; c++) {
    var card = this.getField("card" + ...);
    % Depending on the player the cards need to be aligned top, bot, left or right
    % The PLAYER_POS are left/bot aligned allowing to increase the position depending on c
    if (pIdx \% 2 == 0) {
        card.rect = [
            PLAYER_POS[pIdx][X] - cardWidth + c * perCardW + perCardW * 0.5,
            PLAYER_POS[pIdx][Y] + cardWidth,
            PLAYER_POS[pIdx][X] + cardWidth + c * perCardW + perCardW * 0.5,
            PLAYER_POS[pIdx][Y] - cardWidth
        ];
    } else {
        ...
    }
}
```

## Game Logic

This section explains the game logic and what happens when a card is clicked on.

### Card Selection

Choosing a card is done by clicking on it. This triggers a callback 
in which is tested in which state this card is.

The possible states are:
1. Card is on the stack
2. Card is in the current player hands
3. Card is in an other player hands
4. Card is on the graveyard

The easiest cases are 3. and 4. since these do not require any processing because the
selection is invalid. If the card is on the stack (1.) the card is assigned to the player:

```
% Assign card to the player and update cardowner
var card = this.getField("card" + stack[0]);
cardOwner[stack[0]] = curPlayer;
playerCards[curPlayer].push(stack[0]);
```

Afterwards the player cards are redrawn (`redrawPlayerCards()`) and the card is 
moved from the stack to the new card position on the players hand (`moveCard()`).

Should the player want to play a card from its hand (2.) the card needs to be checked if
it does fit onto the top graveyard card (`validMove()`).
For this both cards are compared, if either the symbol or the color matches the 
move is valid. 

```
const l1 = CARDS[topGraveIdx].length;
const l2 = CARDS[cardIdx].length;

if (c1.charAt(l1 - 2) == c2.charAt(l2 - 2) ||
    gameState.currentColor == c2.charAt(l2 - 1) ||
    ...
) {
    return true;
}
```

OBACHT: Since not every card is two characters in length (10) the test 
is done from the back of the card name.

OBACHT: If the corresponding rules are enables `9` and `J` need special treatment.

If the move is valid the `cardOwner` is updated and the card is pushed to the graveyard.
Furthermore the GUI must be updated:
- The player cards (`redrawPlayerCards`)
- The current color `TextField` (`gameState.currentColor`)
- Move the player card to the graveyard

Additionally the top card of the graveyard needs to be hidden to prevent overdrawing.

```
% Hide last top graveyard card to disable overdrawing
var tmpIdx = graveyard[graveyard.length - 1];
var topCard = this.getField("card" + tmpIdx);
topCard.hidden = true;
```

OBACHT: This is very important, since the ordering of the `TextField`s is not 
influenced by the order in which they were altered, but by the order in which they were
created inside the LaTeX code. And since this order can not be adjusted at runtime, the
`TextField`s are hidden. Otherwise the application would have problem with overdrawing
where card that should be in front are overlaid by other cards that should be behind them.

### Special Rules

Besides the default rules there are some rules that can be enabled or disabled using the GUI.
These rules are more difficult to check for and made an adjustment of the game logic
necessary when responding to a card click.

The new workflow looks like this:

1. start processing special rules
2. player draws or plays a card
3. finish processing special rules

For Part 1. the currently placed card on the graveyard is checked, for three
different cases in which the selected card can not be played:

- If the previous player still needs to select a color
- If the player must skip his move, due to an `8`
- If chaining from the special card is disallowed
- If the player already started taking cards after a `7` or a `King`

Part 3. depends on the action the player tried to do. If the player just wanted to take
a card it is only necessary to check if the player is done drawing or if there are still 
cards to draw (after a `7` or a `King`).
If the player played a card, a more extensive postprocessing is needed.
For each card with special rule the game state is adjusted and sometimes additional 
data must be saved:

- `7`: `gameState.take += Math.min(2, stack.length);`
- `8` with chain: `gameState.skip8 = true;`
- `8` without chain: `nextPlayer();`
- `10`: `gameState.direction *=  -1;`
- `Jack`: `gameState.selectColor = true;` and show color selection fields
- `King`: `gameState.take += Math.min(4, stack.length);`
- `A` skip: `nextPlayer();`
- `A` again: `prevPlayer();`

To sum up, the card played by a player is analyzed as soon as it played for being 
a special card. The result is saved in form of the `gamestate` and reused when the 
next input is made. This allows for actions that do extend one turn like drawing multiple
cards due to a `7` for example.

Additional note - Changing the direction is done by using die `gameState.direction` directly,
like this:
```
function nextPlayer() {
    curPlayer = (curPlayer + gameState.direction + playerCount) \% playerCount;
}
```

### Special GUI Elements

Due to the special rules some special GUI elements are also needed.
To allow a player to skip a turn after an `8` was played a skip button is needed.
Similar to this for buttons are needed with which the player can select a color after
playing a `Jack`. These buttons are connected to their own callbacks and are hidden
or revealed when needed. 
Finally a button of the current color is added in case the current top card of the
graveyard does not match the playable color. This is for example the case after 
a color selection with a `Jack`.

### Reshuffling

In case the stack is empty it is not possible to draw another card, this makes 
it necessary to reshuffle the cards that are on the graveyard to reuse them for the stack.
This is done each time a card is drawn or played since these are the cases in which
the stack or graveyard are updated.
Reshuffling is done identically to the shuffling at startup and also triggers an animation.

OBACHT: The `cardOwner` data is also changed.