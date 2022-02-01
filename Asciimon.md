<p align="center">
  <img src="https://github.com/rwarnking/pdf-games/blob/main/docs/images/asciimon.gif" width="55%"/>
</p>

# Game Rules
In this turnbased game the player needs to continuously fight against opposing creatures.
The player itself has one starting creature.
Each creature has a type and a specific list of four attacks that can be used to inflict damage.
These attacks may or may not be particularly effective against the opponent.
The effectiveness depends on the type of creature and attack and there are seven different types.

Furthermore each defeated creature drops an item that can be used to ease the fights.
These items are:
- Capsule (Capture the current enemy creature, the player can have up to four creatures)
- Drink (Select and heal a player creature)
- Weaken (Damages the enemy creature for a random amount of his HP)
- Levelliquid (Select a player creature and increase level by three)

After almost every player action the enemy gets to make a move.
If the enemy is able to defeat all player creatures the game is over.
There are 30 different creatures and 50 uniquely named attacks.
[more](https://en.wikipedia.org/wiki/Pokémon)

# Options

The GUI allows the player to always restart the game.
Besides that a checkbox is available to enable or disable the damage table, so the player
can see which type is effective against which.

Furthermore there are four buttons accessible that allow the player to make decisions
regarding the current game. The options are:
- Fight
- Change
- Item
- Run
The selection might change the displayed text of these buttons such that the player
for example is able to select the attack to use.

# Implementation Details

This section contains details on how the main functionalities were implemented.

Side note:
Due to the limitations of the used technic (TextField and PDF) it is not possible to
display pixel art or images in general to visualize the creatures.
This results in the use of ASCII art to approximate the look of the creatures
and the attack animations.

## Initialization

Besides the usual setup of the GUI buttons, the game needs to initialize the current
enemy creature and the player creature as well as its items.
Furthermore the game needs to create an array of all creature ASCII visualizations
and the attack data once at the start of the game. The needed data is hardcoded inside the
.tex file.

## Game Logic

This section describes the game logic.
In general the game is idling until the player makes an input which either changes
the GUI or triggers a round.

### GUI Changes

The program keeps track of the current `guiState`.
This allows to display other content in the GUI buttons depending on the current state
and to advance the gamelogic accordingly.
In general it is differentiated between the `MENU` state and all other states,
since besides the `Run` button each other input needs another input and an GUI update.

```
if (guiState == MENU) {
    if (button == RUN) {
        run();
    } else {
        guiState = button;
    }
    updateButtontxt();
}
```

#### `guiState == FIGHT`
The player did press the `Fight` button with the last input and now selected an attack.
This leads to an round execution in which the player attacks and the enemy will
also attack unless the creature was beaten. Afterwards the GUI is reset to show the menu.

#### `guiState == CHANGE`
The player did press the `Change` button with the last input and now selected a creature
leading to a round execution in which the current and the selected creature are switched
and the enemy attacks the creature unless an enemy creature was beaten in the last round.
Afterwards the GUI is reset to show the menu.

#### `guiState == ITEMS`
If player did press the `Item` button with the last input and now selected an item,
the player might need to make another selection, to indicate on which player creature
the item should be used (`guiState == ITEM_SELECT`).
After this step a round is executed in which the item is used and the enemy attacks
unless the enemy creature is beaten by using the item.
Afterwards the GUI is reset to show the menu.

#### Return to Main Menu
No matter in which state the GUI is, it is always possible to return to the main menu
using the `Back` button (`guiState == MENU`).
Furthermore should the player make a non valid selection,
like clicking on an empty item slot the GUI is also reset.

#### Special Cases
There are some special cases in which GUI inputs do not work as they usually would:
- something is currently animated, so no GUI options can be selected
- the game is over, so no GUI options can be selected
- a round is currently processed, so no GUI options can be selected
- own creature needs to be replaced, so only `CHANGE` actions are accepted.
These restrictions should prevent undefined behavior like multiple rounds at the same time.

### Rounds and Turns
A round is started by creating an interval calling `executeRound()`,
in which both the player and the enemy turn are executed.
This is done by keeping track of the current `turnState` also allowing to split
each turn in different phases until all actions are finished and the interval is cleared.

The basic round sequence:
- Idling (ACTION_IDLE): Waiting for an input
- Players choice (ACTION_P_CHOOSE): Setup the player choice (fight, item, ...)
- Player attack (ACTION_P_ATTACK): If player attacks, start attack animation
- Update enemy HP (ACTION_E_HP_UPDATE): Enemy got attacked, update the HP
- Enemy's choice (ACTION_E_CHOOSE): Swap if dead or roll and setup an attack
- Enemy attack (ACTION_E_ATTACK): Start attack animation
- Update player HP (ACTION_P_HP_UPDATE): Player got attacked, update the HP
- Cleanup (ACTION_END): Clear the interval and remove dead creatures

This approach was also selected to ease the addition of new features,
since it would be possible to simple add another phase

### Items
Using an item is similar to an attack move, it is part of the `ACTION_P_CHOOSE` phase
and triggers an enemy attack unless `Weaken` kills the enemy creature.

Usable items are:
- Capsule (Capture the current enemy creature, the player can have up to four creatures)
- Drink (Select and heal a player creature)
- Weaken (Damages the enemy creature for a random amount of his HP)
- Levelliquid (Select a player creature and increase level by three)

The player start with one capsule so the player will not lose as soon as an enemy is
generated that hard counters the player creature.
Every other item can be obtained by beating enemy creatures, which will each drop one item.

### Swapping Creatures
If the player has other creatures then the current one, the player can swap them.
This will lead to an enemy attack unless the player was able to beat the last enemy creature,
in that case the player can swap the creature without penalty.
OBACHT: This is only possible directly after beating the enemy, if the player triggers a
round some other way, this is no longer possible.

### Running

The player may run from the enemy at any point, but this will lead to the player creature
losing one level unless the creature already is at `MIN_LVL`.

### Experience
Each time an enemy creature is beaten the current player creature gets experience points.
The gained XP depend on the specific creature and its level, meaning some
creatures yield more XP on death than others.

```
% Add experience
attacker[CUR_EXP] += attacked[EXP_GAIN] * attacked[LVL];
```

Gaining XP may lead to a level up, this is the case if a creates exceeds a certain
amount of XP. The level does effect the damage a creature deals and the HP a creature has.
OBACHT: There is a maximum level of 100.

```
% Check for level up
if (creature[CUR_EXP] > EXP_TABLE[creature[LVL] + 1]) {
    creature[LVL]++;
    % Increase health after lvl up
    creature[MAX_HP] += Math.ceil(creature[HP_GAIN]);
    creature[CUR_HP] += Math.ceil(creature[HP_GAIN]);
}
```

The `EXP_TABLE` is setup at the beginning of the game and is designed to need
approximately three creates until the next level up.

```
for (var i = 0; i < MAX_LVL + 1; i++) {
    % original formula 250 * i * (i + 1)
    EXP_TABLE.push((START_EXP + 65 * (i - 5)) * (i - 5 + 1));
}
EXP_TABLE.push(Infinity);
```

### Damage Calculation

Unless the `Weaken` attack is used the damage is dependent on the level of the attacker,
the attack damage and the type of the attacker as well as the attack type.
The `DMG_MATRIX` contains the multiplier for each type against each other type.

```
var creatureMul = DMG_MATRIX[source[TYPE]][target[TYPE]];
var attackMul = DMG_MATRIX[attack[TYPE]][target[TYPE]];
var dmg = Math.ceil(attack[DMG] * source[LVL] * creatureMul * attackMul);
% Prevent HP from being below 0
target[CUR_HP] = Math.max(0, target[CUR_HP] - dmg);
```

## Visuals

This section explains how the game is visualized, containing three mayor parts:
- Drawing Creatures
- Display Attack Animations
- Update GUI and Text Animations

### Draw Player and Enemy Creature
The canvas for both creatures is made up by 15 (`fieldHeight`) lines with a width of 30
character (`fieldWidth`).
Using lines is preferred above having a cell (`TextField`) for each character, since
updating that many `TextField`s would slow down the application considerably.
Drawing the creatures linewise has also the advantage, that the ASCII representation is saved
linewise anyway, resulting in a simple lookup in which a line of the creature can just be
assigned to the corresponding line.
Note that it is important to add padding top, bottom, left and right for the incoming creature,
if their height and width and not equal to the canvas dims (`fieldWidth`, `fieldHeight`).

```
% Used to center the creature vertically (m)
var startM = Math.floor(CENTER_M - creature[IMAGE].length * 0.5);

var valueString = "";
for (var m = 0; m < FIELD_HEIGHT; m++) {
    % Centering the creature and add padding top and bottom
    if (startM <= m && m < startM + creature[IMAGE].length) {
        var lineString = creature[IMAGE][m - startM];
        if (lineString.length > FIELD_WIDTH) {
            lineString = lineString.substring(0, FIELD_WIDTH + 1);
        }
        valueString = paddingLeft + lineString + paddingRight;
    } else {
        valueString = EMPTY_LINE;
    }
    addToField("owner" + m, valueString);
}
```

Furthermore this approach allows for easy spawning animations in which the current creature
can slide in from the right, optionally replacing the old creature which is moving to the left
leaving the canvas.

This whole process is done by initializing each line with `fieldWidth` spaces.
If a creature is spawned each creature line is added to the right of the canvas lines.
This results in the creature not being visible. Now an interval is started in which,
the left most character of each line is removed, until each `fieldWidth` characters were
removed. Leading to a nice animation in which the creature slowly moves into the canvas
from the right. If there is already a creature present the process does not need to change,
since it looks like the last creature is leaving the canvas to the left.

```
function frame(owners) {
    if (animationProgress < 0) {
        app.clearInterval(changeAnimationInterval);
        animationProgress = FIELD_WIDTH;
        return;
    }
    for (var idx = 0; idx < owners.length; idx++) {
        % Shift all lines
        for (var m = 0; m < FIELD_HEIGHT; m++) {
            shiftFieldLeft(owners[idx] + m);
        }
    }
    animationProgress--;
}
```

OBACHT: It is not possible to use a single `TextField` for the whole canvas, since this
would complicate saving the ASCII representation and the animation of the creatures.

### Attack Animations and Particle Systems

For each attack type there is one attack animation, each of which is
visualized by using a particle system with up to 20 (`atkAnimCells`) particles.

#### Basic Setup

Since each attack animation uses the same particle system object to save its current state
this object is reset each time a new round is invoked.

The particle system object does contain information like:
- lifetime (number of iterations, number of alive particles, particle lifetime)
- layout info (alignment, symbols, multiline, bold)
- gravity information
- functions
    - emit (what to do when a particle is to be emitted)
    - remove (what to do when a particle is to be deleted)
    - move (what to do for each particle each frame)
    - finished (did the particle system finish)

Furthermore an array of all particles is present with these attributes:
- time alive
- position, rotation
- symbol to show (index of `particleSys.particleSymbols`)
- width, height, text size
- mass, momentum

Finally a canvas object is needed containing information about the player and enemy canvas
in PDF-coordinates. The information include:
- center position
- left and right border position
- top and bottom border position
- 1/2 height and 1/2 width
This only needs to be setup once at the application start.

#### Default Loop

When an attack is selected and a round is started the corresponding animation begins.
Since `executeRound()` is an interval and called until the round is finished,
`processParticles()` is also called repeatedly until the particle system is finished.

```
function executeRound(action, idx) {
    ...
    if (!particleSys.finished()) {
        processParticles();
    } else {
        % continue
        ...
    }
    ...
}
```

To process the particles they are iterated and updated, this might
either mean emitting, removing or moving a particle:

```
function processParticles() {
    for (var p = 0; p < Math.min(particles.length, particleSys.particleCount); p++) {
        % If the particle is dead ...
        if (particles[p][STATE] == DEAD) {
            % ... check whether new particles should be emitted
            var finished = particleSys.iterationCount < particleSys.iterationCur;
            if (!finished) {
                % ... do not process this particle if emitting it failed
                if (!particleSys.emit(p)) {
                    continue;
                }
            }
            % ... if not do not process this particle
            else {
                continue;
            }
        } else if (particleSys.particleLifetime < particles[p][STATE]) {
            particleSys.remove(p);
            continue;
        }
        particleSys.move(p);
        % Draw the particle
        ...
        particles[p][STATE]++;
    }
    particleSys.iterationCur++;
}
```

Overriding the `emit()`, `move()` or `delete()` functions of the `particleSys` object
can be used to achieve different particle effects.

#### Water Attack Animation
The idea is to have a big water body moving across the target canvas.
This is done by using `(` and `)` symbols rotated by 90 degrees,
which are predefined ordered and repeated to build a wave.
Each time the `particleSys` receives an update the wave the symbol index of each particle
is incremented by one to achieve a moving motion.

```
particleSys.particleSymbols = ["(", " )", "(", "(", "(", " )", " )", "(", " )", " )", ""];

particleSys.move = function(p) {
    ...

    % Shift the symbol to get the appearance of moving waves
    particles[p][SYMB] = (particles[p][SYMB] + 1) \% (particleSys.particleSymbols.length - 1);
}
```

Furthermore the particles need to rise in height to symbolize a rising body of water.
For this the top and bottom canvas position are linear interpolated using the particle lifetime.

```
particleSys.move = function(p) {
    var t = particles[p][STATE] / particleSys.particleLifetime;
    % Height and pos of the top line
    const h = particles[1][HEIGHT];
    const bot = canvas.b[target];
    const top = (bot + canvas.halfHeight * 2.0 * 0.75 - h);
    var yPos = (1.0 - t) * (bot + h + 1) + t * top;
    particles[p][POS][Y] = yPos;

    ...
}
```

Finally one particle is added to hide the creature behind it
(this improves the effect immensely).
This particle has a white background and is set to have the width of the complete canvas,
only updating the height, such that the top border matches the other particle positions.

```
var particle = this.getField("atkanim" + 0);
particle.fillColor = color.white;
```

```
particleSys.move = function(p) {
    % Height and pos of the top line
    ...

    % Special case for the overlay particle
    if (p == 0) {
        % Since the alignment of the brackets is somewhat weird the box needs to be
        % shifted by half a wavefrontheight
        particles[p][HEIGHT] = (yPos + h * 0.5 - bot) * 0.5;
        particles[p][POS][Y] = bot + particles[p][HEIGHT];
        return;
    }
    ...
}
```

OBACHT: The `fillcolor` needs to be reset afterwards.

#### Stone Attack Animation
The stone animation makes use of two important features, the gravity and the multiline
particles. This allows to throw three stone shaped particles from the top of the canvas
to the bottom, where they change appearance and bounce slightly.

Each particle is iterates these appearances, beginning after the particle hits the bottom
border:

[##] &#8594; #### &#8594; ## # &#8594; #  # &#8594; #   # &#8594; #    #
[##]

This is supposed to look like a stone breaking and vaporizing into dust.

Each particle is emitted at the top of the canvas and the particles at the side have a
slight motion to the left/right border.

```
particleSys.emit = function(p) {
    ...
    % Determine the start position
    const pos = [
        [s + w * 0.25, top - particles[p][HEIGHT]],
        [s + w * 0.5, top],
        [s + w * 0.75, top - particles[p][HEIGHT]]
    ];
    % Have different movement paths
    const mom = [
        [-2, 2],
        [0, 2],
        [2, 2]
    ]
    ...
}
```

When moving a particle (`particleSys.move()`) gravity is applied to it with the bottom
canvas border as floor, resulting in the particle performing a small jump.

```
particleSys.move = function(p) {
    const bot = canvas.b[target];
    % Just apply physics, let them fall and bounce of the ground
    particles[p][POS] = applyGravityToParticle(p, bot);

    % If the particle has started dissolving, set to next step
    if (...) {
        particles[p][SYMB]++;
    }
    ...
}
```

More information on the gravity function can be found
[here](https://gamedev.stackexchange.com/questions/10277/equation-for-bouncing-graph).

#### Air Attack Animation
The basic idea behind this particle system is to have lines of motion consisting of
four particles and these symbol combinations: `--, >>, ->, ~>, ~~`,
this might for example result in this particle: `>>--~>->`.

Similarly to the stone animation the air animation also uses gravity to move the
particles, but instead of moving them from top to bottom they move from the left to the right.
While not be able to hit a floor-like border.

Emission of the particles is regulated using random numbers:

```
if (getRandomInt(100) > 20) {
    % Do not emit
    ...
}
```

Since each motion line consists of four particles a few problems arise:
1. each following particle should be directly behind the leader particle
2. at the right border the leader particle must despawn and change to the following particle
3. at the left border not all particles are allowed to be visible directly

Regarding 1. the solution is to only apply the gravity to the leader particle and move
the other particles directly behind its predecessor, resulting in each particle dragging
its following particle to the next position.

```
% This is a leader particle
if (p == leader) {
    % Move particle to the right
    pos = applyGravityToParticle(p, bot);
} else {
    % Take the x position of the leader particle
    pos = [particles[p - 1][POS][X], particles[p][POS][Y]];
    % If the leader is already outofbounds
    if (pos[X] >= right - particles[p][WIDTH]) {
        ...
    } else {
        pos[X] -= 2.0 * particles[p][WIDTH];
    }
}
```

For 2. the solution is to check if the leader is already out of bounds and moving
the particle corresponding to this.

```
% If the leader is already outofbounds
if (pos[X] >= right - particles[p][WIDTH]) {
    pos[X] -= 2.0 * particles[p][WIDTH];
    % If the particle is near the leader, move to max
    if (particles[p][POS][X] == pos[X]) {
        pos[X] = right - particles[p][WIDTH];
        particles[p][STATE] = particleSys.particleLifetime;
    }
}
```

If the particle itself is now out of bounds, the particle is marked as removable.

```
if (pos[X] > right - particles[p][WIDTH]) {
    particles[p][STATE] = particleSys.particleLifetime;
    pos[X] = right - particles[p][WIDTH];
}
```

The 3. problem occurs when calling `particleSys.emit()`.
Therefore it can be tested if a particle is a leader, in such a case the particle
can just be spawned. Otherwise it needs to be checked if the leader is not dead
and if the particle would be spawned out of bound, if either of which is the case
the particle is ignored this time and it waits until the leader has respawned.

```
particleSys.emit = function(p) {
    ...
    if (p != leader) {
        % Place the particle directly behind his leading particle
        pos = [particles[p - 1][POS][X], particles[p - 1][POS][Y]];
        pos[X] -= 2.0 * particles[p][WIDTH];
        % If the particle would be placed out of bounds, wait for the next opportunity
        % If the leader is still dead do not emit
        if (pos[X] < left + particles[p][WIDTH] || particles[p - 1][STATE] == DEAD) {
            return false;
        }
    }
    ...
}
```

#### Grass Attack Animation
The grass animation is less complex than the ones already talked about.
Using all available particles (20), each particle should look like a leaf using
`()`, `{}` and `#` as symbols. These move from the source to the target similar to a
small leaf-storm. All particles are rotated by 90 degrees and randomly emitted using
multiple iterations to reuse the particles.

```
particleSys.move = function(p) {
    var t = particles[p][STATE] / particleSys.particleLifetime;
    % Move the particles linearly along the vector from the source to the target
    var src = canvas.c[(target + 1) \% 2];
    var trg = canvas.c[target];
    particles[p][POS][X] = src[X] * (1.0 - t) + trg[X] * t;
    particles[p][POS][Y] += ((trg[Y] - src[Y]) / particleSys.particleLifetime);
}
```

#### Ghost Attack Animation
The ghost animation is the simplest of all. It is simply a number of particles
placed in a circle and moving in a circular fashion to the center of the target canvas,
kind of merging into one big particle and looking like a small psy-explosion.

```
particleSys.move = function(p) {
    var t = particles[p][STATE] / particleSys.particleLifetime;
    const R_X = canvas.halfWidth;
    const R_Y = canvas.halfWidth;
    const ANGLE = (Math.PI * 2.0) / particles.length;
    % Circle motion
    const offsetX = R_X * Math.cos(p * ANGLE + t * Math.PI * 2.0);
    const offsetY = R_Y * Math.sin(p * ANGLE + t * Math.PI * 2.0);
    particles[p][POS][X] = canvas.c[target][X] + (1.0 - t) * offsetX;
    particles[p][POS][Y] = canvas.c[target][Y] + (1.0 - t) * offsetY;
}
```

#### Fluff Attack Animation
The idea behind this attack animation is, that the source creature should throw a cloud
or fluff-ball at the target creature. For this one single particle and
a multiline ASCII representation is needed:

```
  .-:' ;`-.
 (         )
(           )
 (         )
  `-'._._.'
```

Furthermore the gravity function is again utilized to throw the cloud from source to target.
For this the momentum of the particle needs to be set when emitting such that the cloud
flies to the target.

```
particleSys.emit = function(p) {
    ...
    % Different physics since the canvas elements are not equal in height position
    if (target == PLAYER) {
        particles[p][MOMENTUM] = [-35, 15 * 4.0];
    } else {
        particles[p][MOMENTUM] = [40, 15 * 6.5];
    }
    ...
}
```

Finally the cloud expands with time, somewhat like a cloud bomb.

```
particleSys.move = function(p) {
    ...
    % Increase the object over time to get something similar to an fluff explosion
    particles[p][SIZE] *= 1.07;
    particles[p][WIDTH] *= 1.07;
    particles[p][HEIGHT] *= 1.07;
    ...
}
```

#### Fire Attack Animation

The fire attack animation is done by cycling four different fire states, each being
composed out of seven lines with a predefined length and multiple ASCII symbols in it.
For each line is a particle created, allowing to cycle the fire states if the particle is moved.

```
particleSys.emit = function(p) {
    ...
    particles[p][SYMB] = (lines - p - 1) \% particleSys.particleSymbols.length;
    ...
}

particleSys.move = function(p) {
    ...
    particles[p][SYMB] = (lines - p - 1) + lines * (particles[p][STATE] \% frames);
    ...
}
```

On emit the particles are resized to fit the complete width of the target canvas.
When creating the different fire states it is important to only slightly change the appearance
with each step, otherwise the evolution might be to rapid.
For this it is helpful to design rules after which an ASCII character develops.
For example characters that are at the peak of the flame need to change more often,
while characters like `_` or `#` might be useful especially at the bottom.
Furthermore big characters should always develop to smaller character:
`(` &#8594; `)` &#8594; `?` &#8594; `.` &#8594; `*` &#8594; ` `

#### Standard Attack Animation

The appearance of this attack animation is not directly defined by its name,
instead the idea is that the appearance should _feel_ as _standard_ as possible.
This led to one particle that is growing in size while displaying a number.
This number counts form `0` to the damage number that is applied to the target.

### GUI Updates

Besides the creature and the attack animations some texts and healthbars also
need to be animated when changing.

To achieve this animation, the main loop is utilized (`executeRound`), since it is guaranteed
that there only should be animated text while a round is executed. By checking if there is
text that should be animated, the round execution can be temporally paused until the
animation is finished. The same is done for updating the healthbars.

```
% Check for text and healthbar animations
var textCompl = printTextAnimated();
var barCompl = updateHpInfo();
if (!textCompl || !barCompl) {
    return;
}
```

To achieve the animation itself, each time the `executeRound` function
is called and there is still text to animate only one character of this text (`animatedString`)
is added to the displayed value, resulting in the text being gradually displayed and not all at
once.

OBACHT: The text animation is only implemented for the `info` field.

While the same principle can be used for the healthbar and its text
there are more extensive calculation needed.
Regarding the healthbar this is needed since it itself is made up of multiple ASCII characters
each representing a percentage of the target health points.
Therefore it is necessary to know the number of health points each character is representing
which depends on the maximum creature health points.

```
var hpPerBar = creature[i][MAX_HP] / MAX_HP_SYMBS_PER_BAR;
```

Using the text displaying the current health points, it is possible to check whether the
actual creature health is lower, higher or equal to the shown health.
In the first two cases the health points are updated, each time increasing or
decreasing the shown health points by the amount of `hpPerBar`,
allowing to remove or add exactly one ACSII character to the healhbar.

```
% If the gui shows less hp than the creature has, increase the shown hp
if (guiHP[p] < cs[i][CUR_HP]) {
    ...
    for (var b = bars.length; b < barCount; b++) {
        this.getField(guiElemState[i]).value += String.fromCharCode(0x2588);
    }
}
% If the gui shows more hp than the creature has, decrease the shown hp
else if (guiHP[p] > cs[i][CUR_HP]) {
    % Prevent undercutting 0 hp
    guiHP[p] -= Math.min(guiHP[p] - cs[i][CUR_HP], Math.ceil(hpPerBar));
    this.getField(guiElemHp[i]).value = "HP: " + guiHP[p] + " of " + cs[i][MAX_HP];
    % Adjust the amount of bars shown in the status line
    var barCount = Math.round(guiHP[p] / hpPerBar);
    var bars = this.getField(guiElemState[i]).value;
    this.getField(guiElemState[i]).value = bars.substring(0, barCount);
}
```
