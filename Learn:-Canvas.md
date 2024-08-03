## Canvas

`evy` outputs drawing commands to a drawing area called the **canvas**. The canvas is located in the top-right corner of the screen.

<img width="500" alt="evy playground with coordinates and labels" src="https://github.com/foxygoat/evy/assets/1596871/d5b68821-dea6-42c5-a140-89732d779f7d">

Positions on the canvas are defined by a coordinate system, similar to the Cartesian coordinate system used in mathematics. The horizontal dimension is called the **x-axis**, and the vertical dimension is called the **y-axis**. 

A point on the canvas is defined by its **x** and **y coordinates**, which are written as `x y`.  For example, the point `30 60` has an x-coordinate of 30 and a y-coordinate of 60.

<img width="300" alt="Cartesian coordinates with x and y axes and point (30, 60)" src="https://github.com/foxygoat/evy/assets/1596871/5fc9af50-cf65-48f6-a26a-b0f5bdd956d7">

The canvas ranges from coordinates `0 0` to `100 100`. This means that the corners of the canvas have the following coordinates:

- Bottom left: `0 0`  
- Bottom right: `100 0`
- Top left: `0 100`  
- Top right: `100 100`

The center of the canvas has the coordinates `50 50`. The point `30 60` is located 30 units from the left edge of the canvas and 60 units from the bottom edge.

[evy source](https://play.evy.dev/#content=H4sIAAAAAAAAE0WRwW6EIBCG7/MUE86NAV1w8dqkL7HxYJFtSVE2rmnXNn33DgL2NDMfA///h7fFjWCCDwuyVz+YDwZfblzfkVcnAO9mixwF5zCFz9jyxIhQC7fgN7zsQ48XfUZRydTEOfG8tL8SYSVRn/sIcokc4BrmFX/u7tt2J7wOk/Nbx17cMuBzGO0TTmEO99tgLPtNXrREAat9rMgeLCFBMKPtQGWJM0ioOVJQp3gJqY48hKUma7VG2VJtRK47z0t0qGKeus3LLSrRF56laomqzvq72OFBYK2L1e6fC5JQJVXXRJ4/Z7EjO/yTV+MW4+kC/AGSFdVbwgEAAA==).