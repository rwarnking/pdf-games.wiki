# Table of Contents
1. [Latex](#Latex)
    1. [Elements and Attributes](#Elements-and-Attributes)
    2. [Element block](#Element-block)
    3. [Javascript block](#Javascript-block)
    4. [Formatting](#Formatting)
    5. [Resizing](#Resizing)
2. [Javascript](#Javascript)
    1. [Basic Syntax](#Basic-Syntax)
        1. [Variables](#Variables)
        2. [Functions](#Functions)
        3. [Loops](#Loops)
        4. [Arrays](#Arrays)
    2. [Advanced Syntax](#Advanced-Syntax)
        1. [Interval/Timeout](#Intervaltimeout)
        2. [app functions](#app-functions)
        3. [Accessing elements](#Accessing-elements)
        4. [Accessing static global numbers from latex code](#Accessing-static-global-numbers-from-latex-code)
        5. [Math](#Math)
        6. [Time measurement](#Time-measurement)
3. [Attribute and Function lists](#Attribute-and-Function-lists)
    1. [Key and Mouse events](#Key-and-Mouse-events)
    2. [Latex and JS attributes](#Latex-and-JS-attributes)
    2. [Latex-only attributes](#Latex-only-attributes)
    2. [Javascript field functions](#Javascript-field-functions)
4. [Additional Rescources](#Additional-Rescources)

# Latex

## Elements and Attributes

There is only a limited amount of elements that can be used inside the javascript block,
so you need to select one of these and adapt them for your application.
Each of these elements has predefined attributes which are not the same for all of them.
Furthermore: the attributes accessible from the javascript and the latex-code may differ.

These are the available elements:

- \TextField[parameters]{label}
- \CheckBox[parameters]{Check}
- \ChoiceMenu[parameters]{label}{list of choices: (1, 2, ...)}
- \PushButton[parameters]{label}
- \Submit[parameters]{label} (requires environment variable `action`)
- \Reset[parameters]{label}

A complete list of all available attributes and a description of what
they do, can be found [here](#attribute-list).

## Element block

It is encouraged to wrap the complete latex code that contains any kind of element inside a `form`-environment:

```
\begin{Form}[]
\end{Form}
```

The `form`-environment has an `action` parameter to which a URL can be assigned defining where
the form data should be send when pressing a `Submit` button.

OBACHT: This environment variable needs to be set when including a `Submit` button.

## Javascript block

This is the most important part if you want to add your own code.
You will need an environment to put the code,
where you can program in an old version of javascript, using only default syntax and functions
(for example Math.random(), new Date())

```
\usepackage[pdftex]{insdljs}
\begin{insDLJS}[]{JSDateiname}{ApplicationName}
    ...
\end{insDLJS}
```

Additionally, an entry point is needed so that the js-code can be executed;
this should be after the js-environment but before the `begin{document}`.
Obacht: The used name (here initialise) needs to match the function in the js-block.

```
\OpenAction{/S /JavaScript /JS (initialise();)}
```

More on this in the [javascript](#Javascript) chapter!

## Formatting

When using these elements it might be difficult to format them according to your ideas.
In my projects, for loops were used to generate a lot of elements (for example, grids):

```
\usepackage{xinttools}
\xintFor* #1 in {\xintSeq{0}{\fieldWidth-1}} \do {%
  ...
}
```

OBACHT: In combination with `\newline` the alignment might be wrong, prefer using `\\`
or use `flushright` if needed.

```
\begin{flushright}
  ...
\end{flushright}
```

Alternatively, you can arrange them using a tabular environment with removed
whitespaces and dividers:

```
\begin{tabularx}{\textwidth}{@{} *{2}{X} @{}}%
  ...
\end{tabularx}
```

Something similar can also be achieved by using multicolumn:

```
\begin{multicols}{2}
  ...
  \columnbreak
  ...
\end{multicols}
```

For nicer looking buttons each element can be surrounded with a box:

```
\usepackage{tcolorbox}
\begin{tcolorbox}
  ...
\end{tcolorbox}
```

OBACHT1: In combination with `\PushButton`s, the attribute `borderwidth=0` might be useful for alignment.
OBACHT2: To get all boxes to have the same size `\strut` should be added to the label or text.

## Resizing

When you want to alter the amount of elements dynamically at compile time without changing a lot
of code, you can calculate the width and height of elements similar to this:

```
\usepackage[nomessages]{fp}
% Dynamically adjust the cell width and height to the number of cells
% Calculate the max width and height of a block
\FPeval{\resultW}{(\boardWidth * 3 - 2)} % chktex 8
\def\blocksizeW{\dimexpr (\linewidth-\resultW pt)/\boardWidth \relax}

\FPeval{\resultH}{(\boardHeight * 3 + 3)}
\def\blocksizeH{\dimexpr (500 pt -\resultH pt)/\boardHeight \relax}
```

If you need the smaller value of both you can use a simple `if-else`:

```
% Define the cellsize via the smaller amount
% Must be done inside the correct environment so the \linewidth has the correct value
\ifdim\blocksizeW<\blocksizeH
    \def\blocksize{\blocksizeW}
\else
    \def\blocksize{\blocksizeH}
\fi
```

# Javascript

## Basic Syntax

### Variables

All variables should be declared using `var`, `let` will probably not work.
To save information for the complete runtime,
global variables can be used by just defining them outside of a function.

### Functions

Functions should look like this:

```
function functionName(var1, var2, ...) {
}
```

You can also use defaults for variables:

```
function functionName(var1=true) {
}
```

### Loops

The amount of loops available is limited. For example `for each` loops might not work.
It is safest to use old-school for loops:

```
for (var x = 0; x < fieldWidth; x++) {
   ...
}
```

or a `while() { ... }` loop

### Arrays

Both `var array = [];` as well as `var array = new Array();` should work.

A two dimensional array can be initialized with:

```
var array = new Array();
for (var row = 0; row < fieldHeight; row++) {
   var tmp = new Array();
   for (var column = 0; column < fieldWidth; column++) {
      tmp.push(0);
   }
   array.push(tmp);
}
```

For a simple array, this also works ([source](https://stackoverflow.com/questions/12503146/)):
```
var array = Array.apply(null, Array(SIZE)).map(function(){return VALUE});
var array = Array.apply(null, Array(SIZE)).map(_ => VALUE);
var array = Array(SIZE + 1).join(1).split('').map(function(){return VALUE;})
```
OBACHT: These are not supported since they are part of higher ES versions:
```
var array = Array(5).fill(VALUE);
var array = Array.from({length:SIZE}, i => VALUE);
var array = [...Array(SIZE)].map((_, i) => VALUE);
```

## Advanced Syntax

### Interval/Timeout

To get animations or something like a gameloop, an interval is used in which a function is called every x-milliseconds.
Keep in mind that since this is not totally usual, the interval is not totally reliable, so it is difficult to program
time dependent applications (for example where input is needed).

```
var run = app.setInterval("runAll()", 20);
```

The interval can either be ended by a timeout, where after a set amount of time the interval stops.

```
app.setTimeOut("app.clearInterval(run);", number);
```

OBACHT: For unknown reasons it might happen that the given callback to the `setTimeOut` function is not called.

Or the interval can be stopped manually inside a function (for example using a global counting variable) by calling:

```
app.clearInterval(run);
```

The `setTimeOut` function can also be used to call any function after a specified time.

### `app` functions

There are multiple attributes and functions that can be called using the `app` object, which
is available by default.

A complete list can be found
[here](https://github.com/rwarnking/pdf-games/blob/main/docs/js_api_reference.pdf)
starting at page 85.

Some useful attributes are:

- `app.focusRect`: Enables or disables the dotted line rect when buttons are focused
- `app.fs`: An object for controlling the fullscreen settings
- `app.language`: The language can be changed here
- `app.media`: Object for controlling a multimedia player, see doc for more information
- `app.monitors`: Get an array for the monitor information
- `app.platform`: Get the currently running OS
- `app.runtimeHighlight/.runtimeHighlightColor`
- `app.toolbar`: hide the toolbar

Some useful functions are:

- `app.set/clearInterval`
- `app.set/clearTimeOut`
- `app.beep(0-4)`: plays a short sound
- `app.execDialog(...)`
- `app.launchURL(urlstring)`
- `app.mailGetAddr/.mailMsg`
- `app.response(question, title(o), default(o), password(o), label(o))`
    - Opens a textbox where the user can input the answer to the question


### Accessing elements

The latex elements can be accessed by using the name of the field defined in the latex code:

```
var field = this.getField("fieldname");
```

The fields can then be accessed using dot-notation (`field.value = "1"`).

### Accessing static global numbers from latex code

If there are any global variables that need to be accessed, this can be done by:

```
var myVar = AFMakeNumber(\fieldHeight);
```

### Math

As mentioned before, the javascript `Math` library is mostly available.
However, Math.trunc and Math.sign are not available.

OBACHT: The modulo operator (`%`) needs to be escaped since it is recognised as a latex comment
otherwise (`\%`).

OBACHT: Using `(` or `)` without a closing bracket inside a string might cause the program
to not execute. This is most likely due to the latex compiler parsing the brackets.

### Time measurement

The `Date` object can be used to measure time. For example, to benchmark code:

```
var startTime = new Date();
... code ...
var endTime = new Date();
var difference = endTime - startTime;
```

# Attribute and Function lists

This is the complete list of attributes that are available for the different fields.
A more detailed description can be found
[here (JS)](https://github.com/rwarnking/pdf-games/blob/main/docs/js_api_reference.pdf) and
[here (Latex, Chapter 7)](https://ctan.ebinger.cc/tex-archive/macros/latex/contrib/hyperref/doc/hyperref-doc.pdf) and
[here (PDF documentation Chapter 12.7 Page 439)](https://www.adobe.com/content/dam/acom/en/devnet/pdf/pdfs/PDF32000_2008.pdf#page=447&zoom=auto,-215,265)

OBACHT: The attribute name/value in latex might differ from the name/value in JS.
Also, multiple attributes are only available in one of the two.

Value format: JS value / Latex value (description)

<!--
https://stackoverflow.com/questions/11517432/how-to-hide-the-border-for-specified-rows-of-a-table
-->
<style type="text/css">
  tr.noBorder td {
    border: 0;
  }
</style>

## Key and Mouse events

The callbacks in JS can be set like this:
```
this.getField("fieldname").setAction("eventname", "callbackname");
```

In Latex, they can just be added like every other attribute:
```
\TextField[..., onfocus=restart()]{Text field}
```

<table>
  <tr>
    <th>JS name</th>
    <th>Latex name</th>
    <th>Description</th>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>OnBlur</td>
    <td>onblur</td>
    <td>
    The callback function is called after losing the focus.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>OnFocus</td>
    <td>onfocus</td>
    <td>
    The callback function is called after gaining the focus.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>-</td>
    <td>onclick</td>
    <td>
    Latex: The callback function is called after clicking on an element (works for buttons).
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>MouseDown</td>
    <td>onmousedown</td>
    <td>
    JS: When the mouse button is clicked on the field, the callback function is called.<br>
    Latex: Exists but does not work.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>MouseExit</td>
    <td>onmouseout</td>
    <td>
    JS: Every time the mouse leaves the field the callback function is called.<br>
    OBACHT: Does not work when readonly!<br>
    Latex: Exists but does not work.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>MouseEnter</td>
    <td>onmouseover</td>
    <td>
    JS: Every time the mouse hovers over the field the callback function is called.<br>
    OBACHT: Does not work when readonly!<br>
    Latex: Exists but does not work.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>MouseUp</td>
    <td>onmouseup</td>
    <td>
    JS: When the mouse button is clicked and released on the field the callback function is called.
    <br>
    Latex: Exists but does not work.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>Validate</td>
    <td>validate</td>
    <td>
    Triggers when the field loses focus and has changed value in the last focus or <br>
    you change its value and press enter.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>Calculate</td>
    <td>calculate</td>
    <td>
    Allows to show the return value of a calculation, can be dependent on other input fields.<br>
    f.setAction("Calculate", "event.value = 1+1");<br>
    Calculation can be forced with: <br>
    this.calculateNow();
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>Format</td>
    <td>format</td>
    <td>
    Checks the input against the specified format. <br>
    var cFormat = "mm/dd/yyyy"; <br>
    f.setAction("Format", "AFDate_FormatEx(\""+cFormat+"\")"); <br>
    f.setAction("Keystroke", "AFDate_KeystrokeEx(\""+cFormat+"\")");
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>Keystroke</td>
    <td>keystroke</td>
    <td>
    When a key is pressed, the callback function is called every time a key is registered.<br>
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>-</td>
    <td>onchange</td>
    <td>
    Latex: Exists but does not work.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>-</td>
    <td>ondblclick</td>
    <td>
    Latex: Exists but does not work.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>-</td>
    <td>onkeydown</td>
    <td>
    Latex: Exists but does not work.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>-</td>
    <td>onkeypress</td>
    <td>
    Latex: Exists but does not work.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>-</td>
    <td>onkeyup</td>
    <td>
    Latex: Exists but does not work.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>-</td>
    <td>onmousemove</td>
    <td>
    Latex: Exists but does not work.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>-</td>
    <td>onselect</td>
    <td>
    Latex: Exists but does not work.
    </td>
  </tr>
</table>

## Latex and JS attributes

<table>
  <tr>
    <th>JS name</th>
    <th>Latex name</th>
    <th>\TextField</th>
    <th>\PushButton</th>
    <th>\ChoiceMenu</th>
    <th>\CheckBox</th>
    <th>\Submit</th>
    <th>\Reset</th>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>borderStyle</td>
    <td>borderstyle</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">border.s/S (solid), .d/D (dashed), .b/B (beveled),
    <br> .i/I (inset), .u/U (underline)</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Determines field border style.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>delay</td>
    <td>delay</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">true, false</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">
    Delays the redrawing of a field's appearance.
    Useful especially when changing multiple attributes in a row.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>display</td>
    <td>-</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">display.visible, .hidden, .noPrint , .noView</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">
    Controls whether the field is visible in view and print. Does not influence the label text.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>doc</td>
    <td>-</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">
    Returns information of the current document. <br>
    Since an object is returned, the keys can be accessed using: var keys = Object.keys(f.doc); <br>
    The values can than be iterated:
    f.doc[keys[i]]; Obtainable information are e.g. layout and file size.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>fillColor</td>
    <td>backgroundcolor</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">color.black, .white, .transparent, ..., <br>
    [ "RGB", 1, 0, 0 ], [ "CMYK", 1, 0, 0, 0 ] or [ "G", 0.25 ] <br>
    in latex use RGB triple in the range 0..1 e.g. = 0 0 1.0, "...color=" for transparency</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Fills the background of this field. <br>
    OBACHT: Does not fill labeltext background and does not work on buttons when using latex.</td>
  </tr>
    <!----------------------------------------------------->
  <tr>
    <td>hidden</td>
    <td>hidden</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">true, false</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Hides a field if set to true. Does not influence the label text.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>lineWidth</td>
    <td>borderwidth</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">0 (none), 1 (thin default), 2 (medium), 3 (thick)</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Specifies the field border thickness.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>name</td>
    <td>name</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Sets the name of the selected field in Latex and returns it in JS.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>page</td>
    <td>-</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">
    Returns the page the element is on.
    If it spans multiple pages, an array is returned.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>print</td>
    <td>print</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">true, false</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Specifies if the field should be shown in the printed version.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>readonly</td>
    <td>readonly</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">true, false</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">If true, the field value can not be changed.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>rect</td>
    <td>width + height</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">
    [ upper-left x, upper-left y, lower-right x, lower-right y ] <br>
    max height: 842, max width: 596</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">
    Changes the box of the field. Allowing for positioning and size changes. <br>
    OBACHT: Moves only the value field but not the label,
    this means that the button box can be moved but not its text. <br>
    In Latex, it is only possible to specify the width and height of the field.
    (Height does not work on buttons and is dependend on the fontsize, resulting in 
    max(height, fontsize))</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>strokeColor/borderColor</td>
    <td>bordercolor</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">color.black, .white, .transparent, ..., <br>
    [ "RGB", 1, 0, 0 ], [ "CMYK", 1, 0, 0, 0 ] or [ "G", 0.25 ] <br>
    in latex use RGB triple in the range 0..1 e.g. = 0 0 1.0, "...color=" for transparency</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Colors the stroke of this field.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>submitName</td>
    <td>mappingname</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">String</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Used as the name when submitting.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>type</td>
    <td>type</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Returns the field type as a string.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>userName</td>
    <td>altname</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">String</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">A short description of the field. Can be used for tooltips.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>alignment</td>
    <td>align</td>
    <td>x</td>
    <td> </td>
    <td>(x)</td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">"left"/0, "center"/1, "right"/2</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">
    Controls text alignment in the input field. <br>
    OBACHT: Alignment of ChoiceMenu can only be changed in Latex.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>calcOrderIndex</td>
    <td>-</td>
    <td>x</td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">Integer</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">
    Changes the order in which the fields are evaluated. <br>
    After adding a field, it is added to the calculation order array.
    With this attribute the order can be changed.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>charLimit</td>
    <td>maxlen</td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">Integer</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Limits the number of characters that can be input into a field.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>comb</td>
    <td>comb</td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">true, false</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">
    For each character of the textfield value a box is shown.
    These are evenly spaced across the input area. <br>
    OBACHT: charLimit or maxlen needs to be set.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>doNotScroll</td>
    <td>donotscroll</td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">true, false</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Limits the shown input text to the box size.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>doNotSpellCheck</td>
    <td>donotspellcheck</td>
    <td>x</td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">true, false</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Enables or disables spellcheck.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>fileSelect</td>
    <td>fileselect</td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">true, false</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">
    Indicates that the field value is a path to a file, which should be submitted with the form.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>multiline</td>
    <td>multiline</td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">true, false</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Controls text wrapped within the field.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>password</td>
    <td>password</td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">true, false</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">
    When set to true, the field shows asterisks instead of the input characters.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>required</td>
    <td>required</td>
    <td>x</td>
    <td> </td>
    <td>x</td>
    <td>x</td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">true, false</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">When the user submits, the field needs to be non-zero.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>rotation</td>
    <td>rotation</td>
    <td>x</td>
    <td> </td>
    <td>x</td>
    <td>x</td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">0, 90, 180, 270</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">
    Rotate the field value text by the specified angle.
    Does not impact label or the box container.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>textColor</td>
    <td>color</td>
    <td>x</td>
    <td> </td>
    <td>x</td>
    <td>x</td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">color.black, .white, .transparent, ..., <br>
    [ "RGB", 1, 0, 0 ], [ "CMYK", 1, 0, 0, 0 ] or [ "G", 0.25 ] <br>
    in latex use RGB triple in the range 0..1 e.g. = 0 0 1.0, "...color=" for transparency</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Colors the value text of this field (but not the label).</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>textFont</td>
    <td>-</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td> </td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">
    font.Times, .TimesB, TimesI, TimesBI, .Helv (def), .HelvB, .HelvI, .HelvBI,
    .Cour, .CourB, .CourI, .CourBI, .Symbol, .ZapfD
    </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Change the font of the selected field.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>textSize</td>
    <td>charsize</td>
    <td>x</td>
    <td> </td>
    <td>x</td>
    <td>x</td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">Number from 0 to 32767</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Specifies the value text size in points (use pt in latex).</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>value</td>
    <td>value</td>
    <td>x</td>
    <td> </td>
    <td>x</td>
    <td>x</td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">Date, Number or String</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Get or set the value of the field input.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>valueAsString</td>
    <td>-</td>
    <td>x</td>
    <td> </td>
    <td>x</td>
    <td>x</td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Returns the value of a field as a JavaScript string.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>buttonAlignX</td>
    <td>-</td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">Integer</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">... TODO</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>buttonAlignY</td>
    <td>-</td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">Integer</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">... TODO</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>buttonFitBounds</td>
    <td>-</td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">true, false</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">... TODO</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>buttonPosition</td>
    <td>-</td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">
    position.textOnly, .iconOnly, .iconTextV, textIconV, .iconTextH, .textIconH, .overlay
    </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">... TODO</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>buttonScaleHow</td>
    <td>-</td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">scaleHow.proportional, scaleHow.anamorphic</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">... TODO</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>buttonScaleWhen</td>
    <td>-</td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">scaleWhen.always, .never, .tooBig, .tooSmall</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">... TODO</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>highlight</td>
    <td>-</td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">highlight.n (none), .i (invert), .p (push), .o (outline)</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Defines highlight reaction when clicked on.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>commitOnSelChange</td>
    <td>commitonselchange</td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">true, false</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Controls whether the focus is removed after a selection was made.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>currentValueIndices</td>
    <td>-</td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">Integer/Array</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Get or set the currently selected indices of this field.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>defaultStyle</td>
    <td>-</td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">Span object (alignment, textFont, textColor, textSize)<br>
    var style = new Object(); <br>
    style.textColor = color.red;<br>
    this.getField("name").defaultStyle = style;<br>
    </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">
    Collection of attributes that define the appearance of the selected field. <br>
    OBACHT: Field needs to have richText enabled.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>defaultValue</td>
    <td>default</td>
    <td>x</td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">String</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Sets the value of the field to this at startup and after reset.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>editable</td>
    <td>edit</td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">true, false</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Enables writeable combobox, allows to write your own selection.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>exportValues</td>
    <td>-</td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">Array of strings</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">
    Define the textvalues of the possible selections. Can be used after .addField(...)
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>multipleSelection</td>
    <td>-</td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">true, false</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">
    Allows multiple selections if true.<br>
    OBACHT: Only works with \ChoiceMenu[popdown, ...]{}{}
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>numItems</td>
    <td>-</td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Get the number of items in the list.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>radiosInUnison</td>
    <td>radiosinunison</td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">true, false</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">If true: check and uncheck radio buttons with identical name. TODO</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>richText</td>
    <td>richtext</td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">true, false</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Enables rich text format.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>richValue</td>
    <td>richValue</td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6"> Array of span objects <br>
    var spans = new Array();<br>
    spans[0] = new Object();<br>
    spans[0].text = "o";<br>
    spans[0].textColor = color.green;<br>
    f.richValue = spans;</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">
    Assign a richText value to the text field.
    This allows e.g. for individually colored characters.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>style</td>
    <td>
    checkboxsymbol/
    radiosymbol
    </td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td>x</td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="6">
    style.ch/\ding{52} ("check"), .cr/\ding{54} ("cross"), .di ("diamond"), <br>
    .ci ("circle"), .st ("star"), .sq ("square") <br>
    Checkbox symbols in Latex: ZapfDingbats, use \ding{number} from pifont package.
    </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="6">Define glyph style of the selected element.</td>
  </tr>
</table>

<!----------------------------------------------------->
<!----------------------------------------------------->
<!----------------------------------------------------->
<!----------------------------------------------------->

## Latex-only attributes

<table>
  <tr>
    <th>Latex name</th>
    <th>Value</th>
    <th>Description</th>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>checked</td>
    <td>true, false</td>
    <td colspan="4">Specifies if a CheckBox is checked per default.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>combo</td>
    <td>true, false</td>
    <td colspan="4">The ChoiceMenu uses combo style.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>radio</td>
    <td>true, false</td>
    <td colspan="4">The ChoiceMenu uses radio style.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>popdown</td>
    <td>true, false</td>
    <td colspan="4">The ChoiceMenu uses popdown style.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>menulength</td>
    <td>Integer</td>
    <td colspan="4">Specifies the size of the ChoiceMenu, does only work with popdown.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>disabled</td>
    <td>true, false</td>
    <td colspan="4">
    Should disable the field, but until now no effect could be observed. (disabled=true/false)
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>bordersep</td>
    <td>Integer</td>
    <td colspan="4">Exists, but it is unclear what this should do.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>accesskey</td>
    <td>-</td>
    <td colspan="4">
    Exists but does not work.
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>tabkey</td>
    <td>-</td>
    <td colspan="4">
    Exists but does not work.
    </td>
  </tr>
</table>

<!----------------------------------------------------->
<!----------------------------------------------------->
<!----------------------------------------------------->
<!----------------------------------------------------->

## Javascript field functions

<table>
  <tr>
    <th>JS name</th>
    <th>\TextField</th>
    <th>\PushButton</th>
    <th>\ChoiceMenu</th>
    <th>\CheckBox</th>
    <th>\Submit</th>
    <th>\Reset</th>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>setAction</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="5">
    Event (MouseUp, MouseDown, MouseEnter, MouseExit, OnFocus, <br>
    OnBlur, Keystroke, Validate, Calculate, Format),<br>
    Callback
    </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Set a callback for a specified event.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>setFocus</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Changes the focus to this element.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>browseForFileToSubmit</td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">
    Opens a browse-for-file window when called.<br>
    This option needs the field to have the fileSelect attribute of a TextField set to true.<br>
    The function itself should be called inside a callback, for example on a MouseUp event.<br>
    </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Example:</td>
    <td colspan="5">
    function browse() {<br>
        var f = this.getField("TextField");<br>
        f.browseForFileToSubmit();<br>
    }
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>buttonGetCaption</td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="5">0 (normal), 1 (shown when pressed), 2 (shown when hovered)</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">
    Returns the caption of the button (this is not the default text assigned to the button).
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>buttonGetIcon</td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="5">0 (normal), 1 (shown when pressed), 2 (shown when hovered)</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Returns the icon of the button.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>buttonImportIcon</td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="5">cPath (the path to the pdf image), nPage (the page number)</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">
    Allows to import another pdf (image) as an icon.<br>
    f.buttonImportIcon("/.../pdfs/Picture.pdf");
    </td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>buttonSetCaption</td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="5">
    String, Integer - 0 (normal), 1 (shown when pressed), 2 (shown when hovered)
    </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Sets the caption of the button.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>buttonSetIcon</td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td>x</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="5">
    icon object, Integer - 0 (normal), 1 (shown when pressed), 2 (shown when hovered)
    </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Sets the icon of the button.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>checkThisBox</td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td>x</td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="5">Index, true/false</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Checks or unchecks a CheckBox.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>defaultIsChecked</td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td>x</td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="5">Index, true/false</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Sets the default state of the CheckBox.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>isBoxChecked</td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td>x</td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="5">Index (Integer)</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Returns true/false depending on the state of the box.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>isDefaultChecked</td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td>x</td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="5">Index (Integer)</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Returns whether a box is checked per default.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>clearItems</td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Removes all items of a ChoiceMenu. Does not work with radio menus.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>deleteItemAt</td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="5">Index (Integer)</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Removes the selected item of a ChoiceMenu. Does not work with radio menus.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>getItemAt</td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="5">Index (Integer)</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Returns the selected item of a ChoiceMenu. Does not work with radio menus.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>insertItemAt</td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="5">Name (String), ExportName (String), Index (Integer)</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Adds the specified item to the ChoiceMenu. Does not work with radio menus.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>setItems</td>
    <td> </td>
    <td> </td>
    <td>x</td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="5">Array of Strings</td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Sets all items of a ChoiceMenu. Does not work with radio menus.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>getArray</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Returns an array of the values of the child elements.</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>getLock</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Unclear TODO</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>setLock</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="5"></td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Unclear TODO</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>signatureGetModifications</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Unclear TODO</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>signatureGetSeedValue</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Unclear TODO</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>signatureInfo</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="5"></td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Unclear TODO</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>signatureSetSeedValue</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="5"></td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Unclear TODO</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>signatureSign</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="5"></td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Unclear TODO</td>
  </tr>
  <!----------------------------------------------------->
  <tr>
    <td>signatureValidate</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Values:</td>
    <td colspan="5"></td>
  </tr>
  <tr class="noBorder">
    <td></td>
    <td>Description:</td>
    <td colspan="5">Unclear TODO</td>
  </tr>
</table>

# Additional Resources

The most important references are the
[Javascript API reference](https://www.adobe.com/content/dam/acom/en/devnet/acrobat/pdfs/js_api_reference.pdf) and
the documentation of the
[hyperref latex package (Chapter 7)](https://ctan.ebinger.cc/tex-archive/macros/latex/contrib/hyperref/doc/hyperref-doc.pdf).

Sadly, the original link to the
[Javascript api reference](https://www.adobe.com/content/dam/acom/en/devnet/acrobat/pdfs/js_api_reference.pdf)
does not work anymore and therefore requires a wayback machine to access it.

Here are further links:
- [Layout tips](https://www.dickimaw-books.com/latex/admin/html/eforms.shtml)
- [Font problems](https://tex.stackexchange.com/questions/448761)
- [Basics (german)](http://www2.chrisweiss.de/neueHomepage.shtml?computer-formulare)
- [Presentation (german)](https://www.unix-ag.uni-kl.de/_media/latexkurs_2017_interaktive_pdfs.pdf)
- [Presentation (german)](https://entwicklertag.de/karlsruhe/2012/sites/entwicklertag.de.karlsruhe.2012/files/EntwicklertagRogina.pdf)
- [Manual, indsDLJS page 50](http://ctan.math.illinois.edu/macros/latex/contrib/acrotex/doc/eformman.pdf)
- [Small textform example 1](https://tex.stackexchange.com/questions/345568)
- [Small textform example 2](https://tex.stackexchange.com/questions/390225)
- [Colored button example](https://tex.stackexchange.com/questions/470720)
- [Latex coloring details](https://tex.stackexchange.com/questions/148754/)
