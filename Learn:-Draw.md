## Canvas

`evy` outputs drawing commands to a drawing area called **canvas**. The canvas is located in the top-right corner of the screen.

Positions on the canvas are defined by a coordinate system, similar to the cartesian coordinate system used in mathematics. The horizontal dimension is called the **x-axis**, and the vertical dimension is called the **y-axis**. A point on the canvas is defined by its **x** and **y coordinates**. The canvas ranges from coordinates `0 0` to `100 100`. This means that the corners of the canvas have the following coordinates:

- Bottom left: `0 0`  
- Bottom right: `100 0`,
- Top left: `0 100`  
- Top right: `100 100`

<img width="600" alt="evy playground with coordinates and labels" src="https://github.com/foxygoat/evy/assets/1596871/e1147c96-2832-48cb-950e-e04a27d15686">

## Drawing commands

Evy has commands that can be used to create drawings:

- `move x y` sets the position of the drawing pen.
- `line x y ` draws a line from the current position of the pen to the specified coordinates.
- `rect w h` draws a rectangle with the specified width and height.
- `circle r` draws a circle at the current position of the pen with the given radius.
- `color s` sets the color of the drawing pen.
- `width n` sets the width of the drawing pen.
- `clear`, `clear x` clears the drawing area, optionally setting it to a color.

You can explore more drawing commands such as `text`, `ellipse`, `dash` on the [Evy website](https://evy.dev/).

### `move` and `line`

The `move` command sets the position of the drawing pen, and the `line` command draws a line from the current position of the pen to the specified coordinates. For example:

<table>
  <tr>
    <td>
      <pre >
move 20 40
line 50 50</pre>
    </td>
    <td>
      <img width="300" alt="canvas with line" src="https://github.com/foxygoat/evy/assets/1596871/3fb00c0b-824d-4a12-88eb-8ded9c3cdfee">
    </td>
  </tr>
</table>

We use the `move` command to set the pen to position `20 40`. Then, we use the `line` command to draw a line to position `50 50`. This draws a line from the bottom left corner of the canvas to the center of the canvas. Image created with [evy code](https://evy.dev/#content=H4sIAAAAAAAAE0VQ0WrDMAx891cchsIGY1Fa52Wwp8G+oi9urCUC1y6O2277+qlOR42MfTqdzvIY2RfY6yyVrRlzzIoO8azgKqHO6M0xXxhbgiMTJTEG0jCm6zAVCVC2RP9zL6dXGv7bzEt8osATeqINNDoVbp6t+VJW8PaO4tPEIC3odRvoam6CFTQ/uekfHEEenDIKOYX2Hj1xypIqoj9wXNRI73Zb+Ii9/ZTi8ZED7+2Ltkp5OflR56z8XRf5Zbh11N5h51pWpbex7Zp3A4bdPd/+wJo/K3tgsz4BAAA).

Here is an example of how to use these commands to draw a triangle.  Image created with [evy code](https://evy.dev/#content=H4sIAAAAAAAAE01Q20rEMBB9z1ccAgsKYtPdFovgk+BX7Eu2GduBbLKk0VW/3tmkUkNCZs45cx092QR9nTmTVmP0UbyT/xDnyi7PaNU5fhL2Bp1RngOhNxhWc9jQKlBNgymxg8Qkb7/XJObR9H/J58XfGUcTWmN2kNtIxt29Vu/CMp5fkGyYCEYErTwFOaUHRnVKPb7Fb5wBb5ww4lJwpR/5cYkcMrw9kV+kkNh6n+iMo37jZPEaHR31g6QKcbnYUabP9JUX/iF0dQFth0NXUAm9zaor3vUYDiteNrPiT//0Q9X/AuqxOfZsAQAA).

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
      <img width="300" alt="canvas with triangle and grid" src="https://github.com/foxygoat/evy/assets/1596871/47aa0ca5-7039-4ee6-b9d6-0c0610e61403">
    </td>
  </tr>
</table>

### `rect` and `circle`

`rect` draws a rectangle with the given width and height at the current position of the pen.
The position as moved to to `current_x + width` and `current_y + height`.
`circle` draws a circle with the given radius. The centre of the circle is the current position of the 
pen which is not moved.

<table>
  <tr>
    <td>
      <pre >
move 50 50
rect 10 20
rect 30 10</pre>
    </td>
    <td>
      <img width="300" alt="canvas with rectangles and grid" src="https://github.com/foxygoat/evy/assets/1596871/af8b19a9-22cd-46a9-b8ea-8d6ccbb43398">
    </td>
  </tr>
  <tr>
    <td>
      <pre >
move 50 50
circle 10</pre>
    </td>
    <td>
      <img width="300" alt="canvas with rectangles and grid" src="https://github.com/foxygoat/evy/assets/1596871/784a8a33-d545-4ef7-8414-7f9b71d0e21c">
    </td>
  </tr>
</table>

### `color`, `clear` and `width`


![circle](https://github.com/foxygoat/evy/assets/1596871/784a8a33-d545-4ef7-8414-7f9b71d0e21c)

move 
line
rect
circle
color
width
clear