<p align="center">
  <img src="https://github.com/rwarnking/pdf-games/blob/main/docs/images/crossword.gif" width="40%"/>
</p>

# Game Rules
In this game your task is to solve the presented crossword puzzle.
A crossword puzzle is made up of multiple words, that might intersect each other at random
positions at which they share the same character. Until the player solves the riddle,
each word is hidden. The player now has to fill all cells by guessing the words that
should be put into a connected line of cells. To ease the guessing process for each word a
hint can be obtained, in most cases being a similar word or a description of the word meaning.

# Options
The game allows to restart and customize the game.
These customizations are the number of words that should be in the puzzle and the number of
directions in which the words are oriented. The selectable options are:
- up/down and left/right
- up/down, left/right, down/up, right/left
It is to be said, that the number of words needs to be in range of 5 to 15 and is not 
guaranteed to hit this number. It is more like an upper bound because
the game will try to place as many words as selected but may stop earlier if it was not able to.

Furthermore it is possible to check the current input. All empty or wrong cells are then 
outlined red, while they are only marked green (correct) when a complete word is input that
is the right answer.

# Implementation Details

This section contains details on how the main functionalities were implemented.

## Word Lists

Since there is no possibility to add a library of words to the pdf, 
a small wordlist needed to be added. 
This list is sorted by word length to allow for easy selection when distributing the words.
Moreover the list contains more short words to improve the availability of matching words
when distributing. 

```
const WORD_LIST = [
    ["WIND", "BEAN", "HOOK", "COAT", "EASY", "JOKE"], % 4
    ["LEARN", "FAITH", "PROOF", "SOLID", "ALOOF", "PEACE", "BELLY", "ALLOW"], % 5
    ...
    ["COMPETITION", "ANNIVERSARY"] % 11
];
```

Furthermore a list with hints, describing the words was needed.
The list format matches the format of the `WORD_LIST` to use the same indices.
```
const HINT_LIST = [
    ["air moving", "edible pod", "fish trap", "blazer", "like childs play", "pun"], % 4
    ...
    ["duel to gain", "recurring yearly"] % 11
];
```

Finally there are two more lists needed. 
One of which being a modifiable copy of the `WORD_LIST` allowing to iterate all words and 
select these that fit onto the field, while deletion all others.
The other list saves all words that are used in the current iteration of the game (`curWords`).

## The Grid

This section gives information about how the game field are setup.

### Internal Field Representation

The field is internally represented by two arrays with the dimension `FIELD_WIDTH` and 
`FIELD_HEIGHT`. The one representing the current state of the game (`complField`) and the
inputs the player made, while the over saves information about the `solution`.

### Cell Setup

Similar to other games this one has one large field made up of `FIELD_WIDTH` and `FIELD_HEIGHT`
cells. Each cell is connected to a callback function (`cellClicked`) which is called 
when the cursor leaves the cell. This is only needed to convert potential input into upper case
and revert input that does not match characters that are no ASCII letters, like numbers (`1`), 
oder special symbols (`!`). If the input was validated the input is assigned to the internal
representation of the field (`complField`).

Furthermore each cells is connected to a `showHint` and `hideHint` callback.
This might seem unnecessary since the game will generate the position of the hint cells 
and therefore know which cell would absolutely need the callback, but due to the restart
functionality it would be necessary to remove a callback from a field (and this is
was not possible in my tests). Like this the function is called more often, but can 
just check whether the selection is a hint cell or not.

Note: In the beginning all cells are visible, only after the generation finished the unused cells
are hidden. 

## Distribution Algorithm

The distribution of words is the most complex part of this game.
The idea is to add words to the field until either all words were tested or the GUI defined
number of words was reached (`wordCount`). 

Unfortunately the words need to be added with care, since the final result needs to be
fully connected and is not allowed to have single words. 
While the first word can therefore be placed everywhere on the field, 
all following words need to be tested, furthermore since it is not possible to predict which
words will be placed in the future and where they might be placed only the information of the 
already placed words is accessible. 

### Get Valid Positions

To ease testing valid connection points, the positions of each currently available character
on the field are saved inside an array (`charPositions`). 
When checking for valid positions all character of the currently tested word are iterated,
and the `charPositions` array is checked for matching characters and therefore a valid
connection point. Since the search might result in multiple connection points found,
the one needs to be selected which character is most common on the current field.
Using this a more divers set of character remains in the list.

```
% Iterate all characters of the word
for (var l = 0; l < word.length; l++) {
    var char = word.charAt(l).charCodeAt() - 65;
    % If there are idientical characters available
    if (charPositions[char].length > len) {

        % Iterate all possible positions of this character
        for (var pos = 0; pos < charPositions[char].length; pos++) {
            var posInfo = charPositions[char][pos];
            ...
            if (checkCollisionAndOOB()) {
                % Save the startposition
                result = [m, n, oriIdx];
                len = charPositions[char].length;
                ...
            }
        }
    }
}
```

As seen in the example it is important to check if placing the word at the selected position
would either result in an out of bounds or would override characters of another word, leading 
to an invalid placement. To check for the latter case the `solution` array can be checked and
if the array at that position is neither `EMPTY` nor equal to the character of the word, the
placement is invalid and should not be done.

OBACHT: When testing for out of bounds the `hint` cell must also be placeable.

### Adding a Word

If it was possible to calculate a valid position for the current word it is added to the 
internal game representation. This includes the following data structures:

- `complField` (2D-array): add the start icon
- `solution` (2D-array): add the word index
- `curWords` (array): add array of all character coordinates (`m`, `n`)
- for all word character
    - `charPositions` (array): add its `m`, `n` coordinates, for further word adding
    - `solution` (2D-array): add character at `m`, `n`

If adding the word was successful, the count of words that need to be added is reduced by 1.

### Main Loop

Adding single words is repeated until no words are left or the `wordCount` is reached.
To improve the success rate the first word is placed in the center of the field, 
resulting in the most amount of space to connect to the fist word.

Furthermore the length of all words are predefined. When starting the game a list of 
`wordCount` numbers is randomly generated each defining a length of a word. 
This list is sorted such that the biggest numbers are processed first. 
The results in the biggest words being placed at the start, reducing the amount of conflicts
that following words can have (since they will be shorter), while simultaneously 
increasing the amount of available connection points (having a 4 letter startup word would yield
4 connection points, a 8 letter word would give 8).

```
% Create list of random length
var lengthList = [];
for (var i = 0; i < wordCount; i++) {
    var len = getRandomInt(Math.min(FIELD_WIDTH, FIELD_HEIGHT) - 1);
    lengthList.push(len);
}
% Sort length list
lengthList.sort(function(a, b) {
    return b - a;
});
```

Using the length number each time a word is needed the `wordList` is iterated, searching for a
word that matches the required length. If it was not possible to find a word with the required
length all other length are checked and the first result is used.
Each time a word is selected it gets deleted from the `wordList` resulting in the list 
shrinking and being empty if to many words are requested.

```
% Check the list at the current length. If there are no words
% left try another length until a word is found or all sizes are checked
var lIdx = len - 4;
for (var tmp = 0; wordList[lIdx].length == 0; tmp++) {
    if (tmp >= WORD_LIST.length) {
        % The list is empty
        return "###";
    }
    lIdx = (lIdx + 1) \% WORD_LIST.length;
}

% Return a random word for the given length from the list
var wIdx = getRandomInt(wordList[lIdx].length);
var word = wordList[lIdx][wIdx];
% Remove the word such that it can not be tested again
wordList[lIdx].splice(wIdx, 1);
```

OBACHT: A word is deleted even if the word adding is not able to find a valid position
afterwards. This might not seem wise since this can result in crosswords with less then 
the required amount of words, but at the same time it reduces the time spend on testing words
multiple times.

## Hints

This section explains how the different hints are displayed.

### Showing Hints

Each word has one hint, that is assigned to a cell around the first character of the word.
If the mouse cursor hovers over one of these cells, the hint is shown.
This hint is designed to stretch a special `TextField` (`overlay`) over all cells that
belong to this word. This given space for the hint to be displayed by simultaneously 
indicating to which cells the hint belongs. To stretch the `overlay` across the cells 
the `start` and `end` cell of the word are needed. 
These positions are saved inside a list of words (`curWords`) allowing to access these positions
using the word index (`wIdx`) which itself is saved inside the `solution` field.

```
% Get the coordinates of this words cells
var startM = curWords[wIdx][START][M];
var startN = curWords[wIdx][START][N];
var endM = curWords[wIdx][curWords[wIdx].length - 1][M];
var endN = curWords[wIdx][curWords[wIdx].length - 1][N];
```

Using these coordinates the cells can be obtained and therefore the `rect` information can be
accessed. 

```
var startCell = this.getField("cell" + startM + "-" + startN);
var endCell = this.getField("cell" + endM + "-" + endN);
```

This is then used to calculate the new corners of the `overlay` rect.

```
var uLx = Math.min(startCell.rect[0], endCell.rect[0]);
var uLy = Math.max(startCell.rect[1], endCell.rect[1]);
var lRx = Math.max(startCell.rect[2], endCell.rect[2]);
var lRy = Math.min(startCell.rect[3], endCell.rect[3]);

var newRect = [uLx, uLy, lRx, lRy];
...
overlay.rect = newRect;
```

After changing the dimensions of the `rect` the text is assigned.
For this the word needs to be reconstructed to search its hint from the `HINT_LIST`. 
Therefore all characters of the current word are concatenated.

```
var word = "";
for (var c = 1; c < curWords[wIdx].length; c++) {
    var char = solution[curWords[wIdx][c][M]][curWords[wIdx][c][N]];
    word += char;
}
```

Allowing to compare all words from the `WORD_LIST` to this word, resulting in the index that 
is then used to access the correct text from the `HINT_LIST`.
Depending on the direction the overlay text is rotated such that it can be red in all cases.

```
if (lRx - uLx < uLy - lRy) {
    overlay.rotation = 90;
} else {
    overlay.rotation = 0;
}
```

### Hiding Hints

Hiding the hints is much easier, since the `hidden` attribute of the `overlay` field can just 
be set to true. This works, since the `rect` is recalculated each time the hint is shown,
resulting in a recalculation even if the game should restart and the hint position should change.

## Check All Cells

The user needs the option to validate the input made, for this the list of current words 
(`curWords`) is iterated. For each word all its character positions are checked 
if the value in the `complField` matches the value in the `solution`. As soon as one 
character of the checked word is invalid the word is marked as incomplete and the cells are 
marked with `HIGHLIGHT_FALSE_COLOR`. If the word is complete its cells are marked with
`HIGHLIGHT_TRUE_COLOR`.
If all words were marked as complete the game is over.