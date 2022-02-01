<p align="center">
  <img src="https://github.com/rwarnking/pdf-games/blob/main/docs/images/particles_explosions.gif" width="31%"/>
  <img src="https://github.com/rwarnking/pdf-games/blob/main/docs/images/particles_flowers.gif" width="31%"/>
  <img src="https://github.com/rwarnking/pdf-games/blob/main/docs/images/particles_snow.gif" width="31%"/>
</p>

# General Information
In this application you can see a small [particle system](https://en.wikipedia.org/wiki/Particle_system) drawing
particles at random positions.

# Options
The particle system can be reset and the type of the particles can be selected using the GUI.

# Implementation Details

This section contains details on how the main functionalities were implemented.

## Initialization

The main component is the particle array to which a set amount of particles are added.
A particle consists of a lifestate, a position and a symbolindex (`[DEAD, [0, 0], 0]`).
The lifestate defines whether the particle is in use and should be drawn or if it can be recycled.
This attribute can for example be changed when the particle leaves the view screen.
The position defines where on the screen the particle is rendered (in document coordinates) and the symbolindex 
defines which symbol is shown, allowing for similar behavior as in a [texture atlas](https://en.wikipedia.org/wiki/Texture_atlas).

The symbolindex is used to select one symbol from an array of UTF-8 symbol codes.
Similar to these:
```
const SYMBOLS = [
    0x2717,
    0x274D,
    0x2730,
];
```
OBACHT: Only a few UTF-8 symbol codes work!

These can then be written to the field value:
```
field.value = String.fromCharCode(SYMBOLS[0]);
```

Besides the particle array, inside the javascript each particle needs a `TextField`-component
of which the bounding box can be altered. Similar to this:

```
\xintFor* #1 in {\xintSeq{0}{\particleCount-1}} \do {%
    \TextField[bordercolor=white, name=particle#1, readonly=true]{}%
}
```

To make it invisible after startup, the bounding box is changed as soon as possible:

```
var field = this.getField("particle" + idx);
field.rect = [0, 0, 0, 0];
```

## Main Loop

Every frame, all particles need to be iterated over. Depending on whether they are `ALIVE` or `DEAD`, a particle either needs to be moved 
or recycled (reuse the particle to emit a new one). What exactly these functions do depends on the implemented and selected particle system.
Moving a particle might for example mean moving them from the top of the page to the bottom (snow) or could also mean that they are not moving
but rather change in size or change their symbol (explosions).

After modification of a particle, it is important to check whether it is still alive.
When a `DEAD` particle is found, the index can directly be used to save a new emitted particle:
```
particles[idx] = [ALIVE, [pos_x, pos_y], 0];
```

## Drawing

To apply the particle changes to the viewscreen, the bounding box of the `TextField` needs to be adjusted; this is done as follows:

```
var field = this.getField("particle" + idx);
% Adjust the rect position of the TextField
var rect = [
    particles[idx][1][0] - PARTICLE_SIZE_H,
    particles[idx][1][1] + PARTICLE_SIZE_H,
    particles[idx][1][0] + PARTICLE_SIZE_H,
    particles[idx][1][1] - PARTICLE_SIZE_H
];
field.rect = rect;
```

Furthermore the `field.value` needs to be updated when the symbol should change over time.
