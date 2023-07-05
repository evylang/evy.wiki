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
      <img width="250" alt="canvas with line" src="https://github.com/foxygoat/evy/assets/1596871/97a4d9be-d977-44fe-a051-b0a8886448de">
    </td>
  </tr>
</table>

We use the `move` command to set the pen to position `20 40`. Then, we use the `line` command to draw a line to position `50 50`. This draws a line from the bottom left corner of the canvas to the center of the canvas. 

Note, this and all following images are created with [evy code](https://evy.dev/#content=H4sIAAAAAAAAE0WOzWoDMQyE73qKQRBoobTaxHvJtZD3cL3arInXCl6n6Q999zo/tDA6zDAavpDUF/B5ilWZgiVr7i2dmjnHoU7oaLZ3xVrghFLMil6aiPYlDrTUYgcFT0t6kEH36ERWaHppndUj0xhTAmfLf4PyvL5NCoSKhnr5uRzRaLnie4lfunUY/RzT55Z3sXi82qBPmC3bcvRB+ecf1YcD3wY7h42jqh8VfOW9565Hv7nnV3imX/Rq+cr3AAAA).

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
      <img width="250" alt="canvas with triangle and grid" src="https://github.com/foxygoat/evy/assets/1596871/8b176582-3a43-4c4b-8a61-254a66d43086">
    </td>
  </tr>
</table>

### `rect`

The `rect` command draws a rectangle with the given width and height at the pen's current position. If the pen is currently at position `50 50`, and you type `rect 10 20`, the program will draw a rectangle with width `10` and height `20`, and then move the pen to position `60 70`.

<table>
  <tr>
    <td>
      <pre >
move 50 50
rect 10 20
rect 30 10</pre>
    </td>
    <td>
      <img width="250" alt="canvas with rectangles and grid" src="https://github.com/foxygoat/evy/assets/1596871/accaba85-18c6-4015-be73-eb5a6e174b91">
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

