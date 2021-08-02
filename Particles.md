# Particles

<p align="center">
  <img src="docs/images/particles_snow.png" width="47%"/>
  <img src="docs/images/particles_explosions.png" width="47%"/>
</p>


## General information
In this application you can see a small [particle system](https://en.wikipedia.org/wiki/Particle_system) drawing
particles at random positions.

## Options
The particle system can be reset and the type can be selected using the GUI.

## Implementation details

This section contains details on how the main functionalities were implemented.

### Initialisation

The main component is the particle array to which a set amount of particles are added.
A particle consists of a lifestate, a position and a symbolindex (```[DEAD, [0, 0], 0]```).
The lifestate defines wether the particle is used and should be shown or if it can be recycled.
This attribute might for example change when the particle leaves the view screen.
The position defines where on the screen the particle is rendered (in screen coordinates) and the symbolindex 
defines which symbol is shown, allowing for similar behaviour as in an [texture atlas](https://en.wikipedia.org/wiki/Texture_atlas).

OBACHT: For each particle a ```TextField```-component is needed which bounding box can be altered. Similar to this:
```
\xintFor* #1 in {\xintSeq{0}{\particleCount-1}} \do {%
    \TextField[bordercolor=white, name=particle#1, readonly=true]{}%
}
```
To make it invisible after startup the bounding box is changed as soon as possible:
```
var field = this.getField("particle" + idx);
field.rect = [0, 0, 0, 0];
```

### Main loop

Every frame all particles need to be iterated. Depending wether they are ```ALIVE``` or ```DEAD``` a particle either needs to be moved 
or recycled (reuse the particle to emit a new one). What exaclty these function do depends on the implemented and selected particle system.
Moving a particle might for example mean moving them from the top of the page to the bottom (snow) or could also mean that they are not moving
but rather change in size or change their symbol (explosions).

After modification of an particle it is important to check wether it is still alive.
When a ```DEAD``` particle is found the index can directly be used to save a new emitted particle:
```
particles[idx] = [ALIVE, [pos_x, pos_y], 0];
```

### Drawing

To apply the particle changes to the viewscreen the bounding box of the ```TextField``` needs to be adjusted, this is done as follows:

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
