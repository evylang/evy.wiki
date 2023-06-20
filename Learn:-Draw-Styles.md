We have already learned how to create shapes with the Evy drawing commands `move`, `line`, `rect`, `circle` and `color`. We will now learn how to style these shapes with `color`, `width`, `clear` and use the helper `grid`.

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

- `color s` sets the color of the drawing pen.
- `grid` draws a thin, gray grid that is parallel to the x and y axes, with each grid line spaced 10 units apart.
- `clear`, `clear s` clears the drawing area, optionally setting it to a given color.
- `width n` sets the width of the drawing pen to `n` units.

