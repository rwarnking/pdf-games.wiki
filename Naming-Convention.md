This is a collection of naming rules:

- For board games the internal representation of the field should be called `board`.
- A single `TextField` which is part of the `board` should be called `cell`.
- The value of a `cell` should be called `piece`.
- A `cell` on the `board` should be identified by using [matrix coordinates](https://en.wikipedia.org/wiki/Matrix_(mathematics)): 
    `m`, `n` with `M = 0` and `N = 1`.
- The coordinate system of the PDF should be identified by using [cartesian coordinates](https://en.wikipedia.org/wiki/Cartesian_coordinate_system): 
    `x`, `y` with `X = 0` and `Y = 1`.