## Canvas

`evy` outputs drawing commands to a drawing area called **canvas**. The canvas is located in the top-right corner of the screen.

Positions on the canvas are defined by a coordinate system, similar to the cartesian coordinate system used in mathematics. The horizontal dimension is called the **x-axis**, and the vertical dimension is called the **y-axis**. A point on the canvas is defined by its **x** and **y coordinates**. The canvas ranges from coordinates `0 0` to `100 100`. This means that the corners of the canvas have the following coordinates:

- Bottom left: `0 0`  
- Bottom right: `100 0`,
- Top left: `0 100`  
- Top right: `100 100`

<img width="800" alt="evy playground with coordinates and labels" src="https://github.com/foxygoat/evy/assets/1596871/e1147c96-2832-48cb-950e-e04a27d15686">

## Basic drawing commands

Let's look at some commands that create drawing:

```
move 20 40
line 50 80
```
<img width="400" alt="canvas with line" src="https://github.com/foxygoat/evy/assets/1596871/4af4e6b0-3ef5-4e53-9a9f-c1954af01966">

We set the drawing pen with `move` to position `20 40`, that is 20 from the left and 40 from the bottom. From there, we draw with line a line to position `50 80`.


https://evy.dev/#content=H4sIAAAAAAAAE0VQy2rDMBC871cMgkALpV4nNoRCT4F+RS6KtXUWFCnIbvr4+q7lQISEpJmdHY2GHHOBO8UvcfStYT6jpUu+CbaMjilqEvSMPRM1DcaiAcaW6H/v5fzKPQ1rm/MUnzjIiJZ5A5uNaTfPjj6NVby9o/g0CngpsEWwUd0U66X66UI/OIY+uEWoJCnU99iOa9Y0I/qTxMmM7Oy2RS44ug8tHocc5OherFXK09UPlnOWn3nSP0G3Rm077LqKmnSJ7Va867Hf3fH6B47+Aa3Q4uQwAQAA


move 
line
rect
circle
color

width
text
textsize
