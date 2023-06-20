## Drawing commands

Evy has many commands that can be used to create drawings. We will start by looking at `grid`, `move`, `line`, `rect`, `circle` and `color`. You can explore more drawing commands such as `text`, `poly` and more on the [Evy website](https://evy.dev/).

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
      <img width="250" alt="canvas with line" src="https://github.com/foxygoat/evy/assets/1596871/82017114-9433-466a-9ade-ee76b29fd303">
    </td>
  </tr>
</table>

We use the `move` command to set the pen to position `20 40`. Then, we use the `line` command to draw a line to position `50 50`. This draws a line from the bottom left corner of the canvas to the center of the canvas. 

Note, this and all following images are created with [evy code](https://evy.dev/#content=H4sIAAAAAAAAEzWOzQqDMBCE7/sUy4LQQqGxxotXoe+RmlUXols0rf2h795gLXyXmcN80wR2E9LSS2SCRoOmdAm3FBbxscccBr0zngxaA0FGxtIkALpJPLQ6RnzP8uLKYusGCc+KzjI5rNXzAQcddb66hunzH+/nsDOeO8yNyTBxTHPZnn6e3GJhIfIjIq3OrbcllsXWrwcIvloWqpG7AAAA).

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

### `color`

The `color` command changes the color of the drawing pen. Evy supports all [CSS color values](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value), including semi-transparent ones. [CSS (Cascading Style Sheets)](https://developer.mozilla.org/en-US/docs/Web/CSS) is a language used to style websites.
CSS colors can be complex, but Josh Comeau has written a great [article](https://www.joshwcomeau.com/css/color-formats/) explaining them in detail. You can start by using the simpler **named CSS colors**, such as `"red"`, `"blue"`, and `"lightseagreen"`. For a complete list of named CSS colors, see the [Mozilla Developer documentation](https://developer.mozilla.org/en-US/docs/Web/CSS/named-color). For example, if you want to change the color of the pen to red, you would type `color "red"`.

<table>
  <tr>
    <td>
      <pre >
move 50 50
color "gold"
circle 30
color "darkorange"
circle 20
color "red"
circle 10</pre>
    </td>
    <td>
      <img width="250" alt="canvas with concentric circles" src="https://github.com/foxygoat/evy/assets/1596871/c3de2d20-d8ba-4de0-a21f-6aeb0f680457">
    </td>
  </tr>
</table>

### `grid`

The `grid` command  is a helper function that draws a thin, gray grid that is parallel to the x and y axes, with each grid line spaced 10 units apart. This can be useful for understanding the different positions on the canvas.

Here are two simple programs that demonstrate the difference between using grid and not using it:

<table>
  <tr>
    <td>
      <pre >
color "red"
move 50 50
circle 30</pre>
    </td>
    <td>
      <img width="250" alt="canvas with red circle" src="https://github.com/foxygoat/evy/assets/1596871/193ec0e4-7ab8-46b2-a153-f084075bd63d">
    </td>
  </tr>
  <tr>
    <td>
      <pre >
color "red"
move 50 50
circle 30</pre>
    </td>
    <td>
      <img width="250" alt="canvas with red circle and grid" src="https://github.com/foxygoat/evy/assets/1596871/447096c4-73be-4094-b0a1-c0bf7a72e231">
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


### Summary

- `move x y` sets the position of the drawing pen.
- `line x y ` draws a line from the current position of the pen to the specified coordinates `x y`.
- `rect w h` draws a rectangle with the specified width `w` and height `h`.
- `circle r` draws a circle at the current position of the pen with the given radius `r`.
- `color s` sets the color of the drawing pen.
- `grid` draws a thin, gray grid that is parallel to the x and y axes, with each grid line spaced 10 units apart.
- `clear`, `clear s` clears the drawing area, optionally setting it to a given color.
- `width n` sets the width of the drawing pen to `n` units.

