# Latex

## Elements and Attributes

There is only a limited amount of elements that can be used inside the javascript block, so you need to select one of these and adapt them for your 
application. Each of these Elements has predefined attributes which are not the same for all of them. Furthermore: the attributes accessible from
the javascript and the latex-code may differ.

- \PushButton
  - Latex: name, bordercolor, TODO
- \TextField
  - Latex: width, height, bordercolor, name, readonly, TODO
- TODO

## Element block

It is encouraged to wrap the complete latex code that contains some sort of Elements inside a `form`-environment:

```
\begin{Form}
\end{Form}
``` 

## Javascript block

This is the most important part if you want to add your own code. You will need an environment for the code to put in, where you can program an old version of javascript using only default syntax and functions (for example Math.random())

```
\usepackage[pdftex]{insdljs}
\begin{insDLJS}[]{JSDateiname}{ApplicationName}
    ...
\end{insDLJS}
```

Additionally an entrypoint is needed so the js-code is executed, this should be after the js-environment but before the `begin{document}`.
Obacht: The used name (here initialise) needs to match the function in the js-block.

```
\OpenAction{/S /JavaScript /JS (initialise();)}
```

More on this in the [javascript](#Javascript) chapter!

## Formating

When using these elements it might be difficult to format them according to your immagination, in this project for loop where using to generate a
lot of elements with a few lines of code (for example for grids):

```
\usepackage{xinttools}
\xintFor* #1 in {\xintSeq{0}{\fieldWidth-1}} \do {%
  ...
}
```

Alternatively you can arrange them using an tabular environment with removed whitespaces and dividers:

```
\begin{tabularx}{\textwidth}{@{} X X @{}}%
  ...
\end{tabularx}
```

For nicer looking buttons each element can be surrounded by a box:

```
\usepackage{tcolorbox}
\begin{tcolorbox}
  ...
\end{tcolorbox}
```

This might leed to problems regading the centering, try using `\centering` or in difficult cases:

```
\begin{flushright}
  ...
\end{flushright}
``` 

## Resizing

When you want to alter the amount of elements dynamically at compiletime without canging a lot of code, you can calculate the width and height of 
elements similar to this:

```
\usepackage[nomessages]{fp}
% Calculate the max width and height of a block
\FPeval{\resultW}{(\fieldWidth * 4 + 3)}
\def\blocksizeW{\dimexpr (\linewidth-\resultW pt)/\fieldWidth \relax}

\FPeval{\resultH}{(\fieldHeight * 4 + 3)}
\def\blocksizeH{\dimexpr (500 pt -\resultH pt)/\fieldHeight \relax}
```

If you need the smaller value of both you can use a simple `if-else`:

```
% Define the blocksize via the smaller amount
\ifnum\blocksizeW<\blocksizeH
    \def\blocksize{\blocksizeW}
\else
    \def\blocksize{\blocksizeH}
\fi
``` 

# Javascript

## Basic syntax

### Variables

All variables should be declared using `var`, `let` will probably not work.
To safe information for the complete runtime, global varibles can be used by just defining them outside of a function.

### Functions

Functions should look like this:

```
function functionName(var1, var2, ...) {
}
```

### Loops

The amount of loops available is limited. For example `for each` loops might not work. It is safest to use oldshool loops:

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

## Advanced Syntax

### Interval

To get animations or something like a gameloop an interval is used in which a function is called every x-milliseconds. 
Keep in mind that since this is not totally usual, the interval is not totally reliable, so it is difficult to program
time dependent applications (for example where input is needed).

```
var run = app.setInterval("runAll()", 20);
```

The inteval can either be ended by a timeout where after a set amount of time the interval does stop.

```
app.setTimeOut( "app.clearInterval(run);", number);
```

Or the inteval can be stopped manually inside a function (for example using a global counting variable) by calling:

```
app.clearInterval(run);
```

### Accessing elements

The latex-elements can be accessed by using the name of the field defined in the latex-code:

```
var field = this.getField("fieldname");
```

The fields can then be accessed using dot-notation (`field.value = "1"`).

### Accessing static global numbers from latex code

If there are any global variables that need to be accessed, this can be done by:

```
var myVar = AFMakeNumber(\fieldHeight);
```

## Additional Rescources

- https://mirror.informatik.hs-fulda.de/tex-archive/macros/latex/contrib/hyperref/doc/hyperref-doc.html
- https://tex.stackexchange.com/questions/345568/making-fillable-forms-in-latex-using-textfield-and-checkbox
- http://www2.chrisweiss.de/neueHomepage.shtml?computer-formulare
- https://tex.stackexchange.com/questions/390225/add-text-field-in-which-10-lines-of-text-can-be-written-electronically
- https://www.unix-ag.uni-kl.de/_media/latexkurs_2017_interaktive_pdfs.pdf
- https://entwicklertag.de/karlsruhe/2012/sites/entwicklertag.de.karlsruhe.2012/files/EntwicklertagRogina.pdf
- Ab seite 50: http://ctan.math.illinois.edu/macros/latex/contrib/acrotex/doc/eformman.pdf
- Colored pushbutton: https://tex.stackexchange.com/questions/470720/change-backgroundcolor-of-pushbutton-hyperref-package
- https://www.adobe.com/content/dam/acom/en/devnet/acrobat/pdfs/js_api_reference.pdf,
sadly this link does not work anymore, but you can still access the page if you find it on a page
like "Wayback Machine"
