Evy has many commands that can be used to make drawings. We will start by creating shapes with `move`, `line`, `rect`, and `circle`. 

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
      <img width="250" alt="canvas with line" src="https://github.com/foxygoat/evy/assets/1596871/eacc92ad-caca-429e-b7a4-0c9090cec263">
    </td>
  </tr>
</table>

We use the `move` command to set the pen to position `20 40`. Then, we use the `line` command to draw a line to position `50 50`. This draws a line from the bottom left corner of the canvas to the center of the canvas. 

Note, this and all following images are created with [evy code](https://evy.dev/#content=H4sIAAAAAAAAE0WNOw7CMBAF+z3FamuKhNhNWiTuYewNWWFnkWMIH3F3rBAJ6TUzxTwf2WWkZZTCBF6jVjrFW4VFQhmxhaR3xn2DpoEoE6Nt6gDOWQIMOhV8z/Li3uDgksRnT0fJDg8aeIdJJ52vzjN9/nHnL/SrtgY7A4UfBWl92LyxaLvNr3cEXx0DCcCpAAAA).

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
      <img width="250" alt="canvas with triangle and grid" src="https://github.com/foxygoat/evy/assets/1596871/d642301e-8a2c-4d11-b217-9b40582829f6">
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
      <img width="250" alt="canvas with rectangles and grid" src="https://github.com/foxygoat/evy/assets/1596871/85e3093a-3f51-4dc9-9556-ef59ab1ea966">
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
      <img width="250" alt="canvas with rectangles and grid" src="https://github.com/foxygoat/evy/assets/1596871/1496fd03-9fe7-41d8-b3dc-19e74d831ba8">
    </td>
  </tr>
</table>

### Summary

- `move x y` sets the position of the drawing pen.
- `line x y ` draws a line from the current position of the pen to the specified coordinates `x y`.
- `rect w h` draws a rectangle with the specified width `w` and height `h`.
- `circle r` draws a circle at the current position of the pen with the given radius `r`.

