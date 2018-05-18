# AVS Expression Help

## General

Many AVS effects allow you to write simple expressions to control
visualization. Here is a brief summary of how to write AVS code.

Many aspects of AVS code are similar to C (including comments).

You can create new variables just by using them, and you can read
and write predefined variables (of which each effect has its own)
to interact with the effect. Note that variables are all floating
point numbers (no strings), and the maximum length of a variable's
name is 8 characters (anything longer will be ignored.

So, to create a variable, you can simply use it, for example:

    x = 5;

You can also use a variety of operators and math functions to
modify variables, see the [Operators](#operations) and [Functions](#functions) sections.

Code can include C and C++ style comments:

    // using the doubleslash comments until the end of the line
    /* using the classic C comments
       comment a block of text */

You can combine operators and functions into expressions, such
as:

    x = 5 * cos(y) / 32.0; // this does some leetness right here

You can use multiple expressions by seperating them with one or
more semicolons, for example:

    x = x * 17.0; x = x / 5; y = pow(x,3.0);

It is worth noting that extra whitespace (spaces, newlines) is
ignored, so if you need to space things out for clarity, you can.

## Operators

The following operators are available:

### `=`

assigns a value to a variable.

**Example:**

    var=5;

### `+`

adds two values, returns the sum.

**Example:**

    var=5+var2;

### `-`
  subtracts two values, returns the difference.

**Example:**

    `var=5-var2;`

### `*`
  multiplies two values, returns the product.

**Example:**

    `var=5*var2`;

### `/`

divides two values, returns the quotient.

**Example:**

    var=5/var2;

### `%`

converts two values to integer, performs division, returns remainder

**Example:**

    var=var2%5;

### `|`

converts two values to integer, returns bitwise OR of both values

**Example:**

    var=var2|31;

### `&`

converts two values to integer, returns bitwise AND of both values

**Example:**

    var=var2&31;Functions available from code:

## Functions

Functions available from code:

### `abs(value)`

returns the absolute value of `value`

### `sin(value)`

returns the sine of the radian angle `value`

### `cos(value)`

returns the cosine of the radian angle `value`

### `tan(value)`

returns the tangent of the radian angle `value`

### `asin(value)`

returns the arcsine (in radians) of `value`

### `acos(value)`

returns the arccosine (in radians) of `value`

### `atan(value)`

returns the arctangent (in radians) of `value`

### `atan2(value,value2)`

returns the arctangent (in radians) of `value`/`value2`

### `sqr(value)`

returns the square of `value`

### `sqrt(value)`

returns the square root of `value`

### `invsqrt(value)`

returns the reciprocal of the  square root of `value` (1/sqrt(value)) (uses a fast approximation, may not always = 1/sqrt(value) :smile:

### `pow(value,value2)`

returns `value` to the power of `value2`

### `exp(value)`

returns e to the power of `value`

### `log(value)`

returns the log in base e of `value`

### `log10(value)`

returns the log in base 10 of `value`

### `floor(value)`

returns the largest integer less than or equal to `value`

### `ceil(value)`

returns the smallest integer greater than or equal to `value`

### `sign(value)`

returns the sign of `value` (-1.0 or 1.0, or 0.0 or -0.0 for 0.0 or -0.0)

### `min(value,value2)`

returns the smallest of `value` and `value2`

### `max(var,var2)`

returns the greatest of `value` and `value2`

### `sigmoid(value,value2)`

returns sigmoid function value of x=`value` (`value2`=constraint)

### `rand(value)`

returns a random integer between 0 and `value`

### `band(value,value2)`

returns a boolean AND of `value` and `value2`

### `bor(value,value2)`

returns a boolean OR of `value` and `value2`

### `bnot(value)`

returns a boolean NOT of `value`

### `if(condition,valtrue,valfalse)`

returns 'valtrue' if 'condition' is nonzero, returns 'valfalse' otherwise.

new in AVS 2.8+: only one of valtrue/valfalse is evaluated, depending on condition

### `assign(dest, source)`

if `dest` is a variable, assigns the value of `source` to it. returns the value of `source`.

a little trick: `assign(if(v,a,b),1.0);` is like if V is true, `a=1.0`, otherwise `b=1.0`. :smile:

### `exec2(parm1, parm2)`

evaluates `parm1`, then `parm2`, and returns the value of `parm2`.

### `equal(value,value2)`

returns 1.0 if `value` is equal to `value2`, otherwise returns 0.0

### `above(value,value2)`

returns 1.0 if `value` is greater than `value2`, otherwise returns 0.0

### `below(value,value2)`

returns 1.0 if `value` is less than `value2`, otherwise returns 0.0

### `getosc(band,width,channel)`

returns waveform data centered at `band`, (0..1), sampled `width` (0..1) wide. `channel` can be: 0=center, 1=left, 2=right. return value is (-1..1)

### `getspec(band,width,channel)`

returns spectrum data centered at `band`, (0..1), sampled `width` (0..1) wide. `channel` can be: 0=center, 1=left, 2=right. return value is (0..1)

### `gettime(start_time)`

returns time in seconds since `start_time`

`start_time` can be 0 for time since boot)
`start_time` can be -1.0 for current play time in seconds
`start_time` can be -2.0 for current play length in seconds

### `getkbmouse(which_parm)`

returns information about the location and state of the keyboard or mouse

`which_parm` = 1: mouse X position (-1..1 is onscreen)
`which_parm` = 2: mouse Y position (-1..1 is onscreen)
`which_parm` = 3: mouse left button state (0 up, 1 down)
`which_parm` = 4: mouse right button state (0 up, 1 down)
`which_parm` = 5: mouse middle button state (0 up, 1 down)
`which_parm` > 5: (GetAsyncKeyState(which_parm)&0x8000)?1:0

### `megabuf(index)`

can be used to get or set an item from the 1 million item temp buffer

to get, use:   `val=megabuf(index);`
to set, use:   `assign(megabuf(index),val);`

### `gmegabuf(index)`

can be used to get or set an item from the global 1 million item buffer

to get, use:   `val=gmegabuf(index);`
to set, use:   `assign(gmegabuf(index),val);`

### `loop(count, statement)`

executes <statement> <count> times. `count` is evaluated once and clamped

to 0..4096. best used with `exec2()` and `exec3()` and `assign()`. Note that
the return value of `loop()` is undefined and should not be used.

## Constants

### `$PI`

can be used in place of '3.14159'

### `$E'`

can be used in place of '2.71828'

### `$PH`

can be used in place of '1.618033'

Numbers can be specified as integers or as floating point (i.e. '5' or '5.0' or '5.00001')

## Superscope

*Superscope tutorial goes here*

But for now, here is the old text:

You can specify expressions that run on Init, Frame, and on Beat.

### `n`

specifies the number of points to render (set this in Init, Beat, or Frame).

For the 'Per Point' expression (which happens 'n' times per frame), use:

### `x`

the horizontal coordinates to draw to (-1..1)

### `y`

the vertical coordinates to draw to (-1..1)

### `i`

is the position of the scope (0..1)

### `v`

is the value at that point (-1..1).

### `b`

is 1 if beat, 0 if not.

### `red`

'green' and 'blue' are all (0..1) and can be modified

### `linesize`

can be set from 1.0 to 255.0

### `skip`

can be set to >0 to skip drawing the current item

### `drawmode`

can be set to > 0 for lines, <= 0 for points

### `w`

is the width of the screen, in pixels.

### `h`

is the height of the screen, in pixels.

*Anybody want to send me better text to put here? Please :smile:*

## Dynamic Distance Modifier

The dynamic distance modifier allows you to dynamically (once per frame)
change the source pixels for each ring of pixels out from the center.
In the `pixel` code section, `d` represents the distance in pixels
the current ring is from the center, and code can modify it to
change the distance from the center where the source pixels for
that ring would be read. This is a terrible explanation, and if
you want to make a better one send it to me.

**Examples:**

Zoom in:

    d=d*0.9

Zoom out:

    d=d*1.1

Back and forth:

    // Pixel
    d=d*(1.0+0.1*cos(t));
    
    // Frame
    t=t+0.1

## Dynamic Movement

*Dynamic movement help goes here (send me some :smile:)*

## Dynamic Shift

*Better Dynamic shift help goes here (send me some :smile:)*

Variables:

### `x`

amount to shift horizontally (in pixels - set these)

### `y`

amount to shift vertically (in pixels - set these)

### `w`

width (in pixels)

### `h`

height (in pixels)

### `b`

Beat

### `alpha`

alpha value (0.0-1.0) for blend
