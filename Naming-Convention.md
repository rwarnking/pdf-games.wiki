This is a collection of naming rules.

# Representation
- For board games the internal representation of the field should be called `board` or `canvas`.
- A single `TextField` which is part of the `board` should be called `cell`.
- The value of a `cell` should be called `piece` (`const PIECE = ...`) or sometimes `stone`.

# Coordinates
- A `cell` on the `board` should be identified by using [matrix coordinates](https://en.wikipedia.org/wiki/Matrix_(mathematics)): 
    `m`, `n` with `M = 0` and `N = 1`.
- The coordinate system of the PDF should be identified by using [cartesian coordinates](https://en.wikipedia.org/wiki/Cartesian_coordinate_system): 
    `x`, `y` with `X = 0` and `Y = 1`.

# Player input
- Player inputs that select one `cell` on the `board` are called `selection`/`lastSelection` 
- The location at which a `piece` is located should be called `position`/`pos`.
- Potential player inputs moving a `piece` are called `move`.
- A move might consist out of a `target`/`tgt` and a `source`/`src` `cell` or `position`.

# Functions
- Functions that validate input should be called `valid...()`/`validate...()`.
- The code probably should contain a `draw()`/`drawAll()` function.
- The code probably should contain a `highlight()`/`highlightCell()` function.

# Arrays
- If there is a constant array of directions in which something can move use `DIRS = []`.
- Constant symbol arrays should be called `..._SYMBOLS = []`.
- Constant color arrays should be called `..._COLORS = []`.

# `TextField`

## Order of Entrys

- name
- width
- height
- bordercolor, backgroundcolor, textcolor, borderwidth
- align
- misc
- readonly
- hidden

# GUI
- GUI elements should be called `field`.

# Style
- Prefer LaTeX `align = 1` above JavaScript `.alignment = "center";`
- Prefer `app.focusRect = false;` + `backgroundcolor=` above `.highlight = "none";`
- Add `bordercolor=, backgroundcolor=, borderwidth=0` to all buttons
- Use LaTeX `readonly` instead of `readonly=true`
- `JSDateiname`: all small caps