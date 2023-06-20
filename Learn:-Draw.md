## Canvas

`evy` outputs drawing commands to a drawing area called **canvas**. The canvas is located in the top-right corner of the screen.

<img width="500" alt="evy playground with coordinates and labels" src="https://github.com/foxygoat/evy/assets/1596871/d5b68821-dea6-42c5-a140-89732d779f7d">

Positions on the canvas are defined by a coordinate system, similar to the Cartesian coordinate system used in mathematics. The horizontal dimension is called the **x-axis**, and the vertical dimension is called the **y-axis**. 

A point on the canvas is defined by its **x** and **y coordinates**, which are written as `x y`.  For example, the point `30 60` has an x-coordinate of 30 and a y-coordinate of 60.

<img width="250" alt="Catesian coordinates with x and y axes and point (30, 60)" src="https://github.com/foxygoat/evy/assets/1596871/e9fe7dea-3b3d-4f9b-aefe-166f951ec818">

The canvas ranges from coordinates `0 0` to `100 100`. This means that the corners of the canvas have the following coordinates:

- Bottom left: `0 0`  
- Bottom right: `100 0`,
- Top left: `0 100`  
- Top right: `100 100`

The center of the canvas has the coordinates `50 50`. The point `10 20` is located 10 units from the left edge of the canvas and 20 units from the bottom edge.

## Drawing commands

Evy has commands that can be used to create drawings:

- `move x y` sets the position of the drawing pen.
- `line x y ` draws a line from the current position of the pen to the specified coordinates `x y`.
- `rect w h` draws a rectangle with the specified width `w` and height `h`.
- `circle r` draws a circle at the current position of the pen with the given radius `r`.
- `color s` sets the color of the drawing pen.
- `clear`, `clear s` clears the drawing area, optionally setting it to a given color.
- `width n` sets the width of the drawing pen to `n` units.

You can explore more drawing commands such as `text`, `ellipse`, `dash` and more on the [Evy website](https://evy.dev/).

### `move`

The `move` command sets the position of the drawing pen, and the `line` command draws a line from the current position of the pen to the specified coordinates. For example:

<table>
  <tr>
    <td>
      <pre >
move 20 40
line 50 50</pre>
    </td>
    <td>
      <img width="250" alt="canvas with line" src="https://github.com/foxygoat/evy/assets/1596871/3fb00c0b-824d-4a12-88eb-8ded9c3cdfee">
    </td>
  </tr>
</table>

We use the `move` command to set the pen to position `20 40`. Then, we use the `line` command to draw a line to position `50 50`. This draws a line from the bottom left corner of the canvas to the center of the canvas. 

Note, this and all following images are created with [evy code](https://evy.dev/#content=H4sIAAAAAAAAE0VQ0WrDMAx891cchsIGY1Fa52Wwp8G+oi9urCUC1y6O2277+qlOR42MfTqdzvIY2RfY6yyVrRlzzIoO8azgKqHO6M0xXxhbgiMTJTEG0jCm6zAVCVC2RP9zL6dXGv7bzEt8osATeqINNDoVbp6t+VJW8PaO4tPEIC3odRvoam6CFTQ/uekfHEEenDIKOYX2Hj1xypIqoj9wXNRI73Zb+Ii9/ZTi8ZED7+2Ltkp5OflR56z8XRf5Zbh11N5h51pWpbex7Zp3A4bdPd/+wJo/K3tgsz4BAAA).

### `line`

The `line` command draws a line from the current position of the pen to the specified coordinates. The current position of the pen is updated to new coordinates. Here is an example of how to draw a triangle.

<table>
  <tr>
    <td>
      <pre >
move 20 40
line 50 80
line 80 40
line 20 40</pre>
    </td>
    <td>
      <img width="250" alt="canvas with triangle and grid" src="https://github.com/foxygoat/evy/assets/1596871/47aa0ca5-7039-4ee6-b9d6-0c0610e61403">
    </td>
  </tr>
</table>

### `rect`

The `rect` command draws a rectangle with the given width and height at the pen's current position. If the pen is currently at position `50 50`, and you type rect `10 20`, the program will draw a rectangle with width 10 and height 20, and then move the pen to position `60 70`.

<table>
  <tr>
    <td>
      <pre >
move 50 50
rect 10 20
rect 30 10</pre>
    </td>
    <td>
      <img width="250" alt="canvas with rectangles and grid" src="https://github.com/foxygoat/evy/assets/1596871/af8b19a9-22cd-46a9-b8ea-8d6ccbb43398">
    </td>
  </tr>
</table>

### `circle`

The `circle` command draws a circle with the given radius. The center of the circle is the pen's current position, and the pen does not move.

For example, if the pen is currently at position `50 50`, and you type `circle 10`, the program will draw a circle with radius 10, centered at position `50 50`. The pen will still be at position `50 50` after the circle is drawn.

<table>
  <tr>
    <td>
      <pre >
move 50 50
circle 10</pre>
    </td>
    <td>
      <img width="250" alt="canvas with rectangles and grid" src="https://github.com/foxygoat/evy/assets/1596871/784a8a33-d545-4ef7-8414-7f9b71d0e21c">
    </td>
  </tr>
</table>

### `color`

The `color` command changes the color of the drawing pen. Evy supports all [CSS color values](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value), including semi-transparent ones. [CSS (Cascading Style Sheets)](https://developer.mozilla.org/en-US/docs/Web/CSS) is a language used to style websites.
CSS colors can be complex, but Josh Comeau has written a great [article](https://www.joshwcomeau.com/css/color-formats/) explaining them in detail. You can start by using the simpler **named CSS colors**, such as `"red"`, `"blue"`, and `"lightseagreen"`. For a complete list of named CSS colors, see the [Mozilla Developer documentation](https://developer.mozilla.org/en-US/docs/Web/CSS/named-color).

For example, if you want to change the color of the pen to red, you would type `color "red"`. If you want to change the color of the pen to a semi-transparent blue, you would type `color "rgba(0, 0, 255, 0.5)"`.

<table>
  <tr>
    <td>
      <pre >
move 50 50
color "gold"
circle 40
color "orange"
circle 35
color "darkorange"
circle 30
color "orangered"
circle 25
color "red"
circle 20
color "firebrick"
circle 15
color "darkred"
circle 10
color "maroon"
circle 5</pre>
    </td>
    <td>
      <img width="250" alt="canvas with rectangles and grid" src="https://github.com/foxygoat/evy/assets/1596871/04947878-516d-4f13-9a29-eec1518fdc3e">
    </td>
  </tr>
</table>

### Transparent Colors and Code Comments

Here is an example of how to use semi-transparent colors in Evy. We also introduce code comments in this example. Code comments are text that is ignored by the computer. They are used to provide explanatory notes on code. To create a code comment, simply type two forward slashes `//`. Everything after the two forward slashes until the end of the line will be ignored by the computer.

The following code draws two squares, one red and one blue. The blue square is semi-transparent, while the red square is opaque.

<table>
  <tr>
    <td>
      <pre >
move 20 20
color "red"
rect 40 40

move 40 40
// semi trasparent blue
color "rgba(0, 0, 255, 0.5)"
rect 40 40</pre>
    </td>
    <td>
      <img width="250" alt="canvas with transparent rectangles and grid" src="https://github.com/foxygoat/evy/assets/1596871/3fe0f4b5-0d22-4795-b1bd-2c8280af5533">
    </td>
  </tr>
</table>

### `clear`

The `clear` command clears the canvas.

<table>
  <tr>
    <td>
      <pre >
move 50 50
circle 30
clear
rect 5 40</pre>
    </td>
    <td>
      <img width="250" alt="canvas with single rectangle" src="https://github.com/foxygoat/evy/assets/1596871/b3c62bf4-38db-485d-b218-369bf9673db4">
    </td>
  </tr>
</table>

Optionally, you can specify a color to clear the canvas to. In the following example, the canvas is cleared to green:

<table>
  <tr>
    <td>
      <pre >
move 50 50
circle 10
clear "green"</pre>
    </td>
    <td>
      <img width="250" alt="empty canvas with green background" src="https://github.com/foxygoat/evy/assets/1596871/13d9d457-59dd-401b-b6d7-a17ec5fa7235">
    </td>
  </tr>
</table>

### `width`

The `width` command sets the thickness of the line drawn by the pen.
The following code will draw a series of lines of different thicknesses:

<table>
  <tr>
    <td>
      <pre >
move 45 90
line 45 80
width 0.5
line 45 70
width 1
line 45 60
width 5
line 45 50
width 10
line 45 30
</pre>
    </td>
    <td>
      <img width="250" alt="vertical lines with varying thickness" src="https://github.com/foxygoat/evy/assets/1596871/56002b98-7cb3-47ce-b17c-51382d0873b3">
    </td>
  </tr>
</table>