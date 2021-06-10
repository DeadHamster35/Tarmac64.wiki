## Kart goes through surface or drives onto a wall
Kart's stick continuously to their current geographical object. Transferring to new geography requires the beginning of a new object parallel to the old object or an aerial maneuver (ex. a jump).

## Index out of range error

Normally due to a triangle being too long. Try splitting the longest triangles into multiple triangles.

## Scaling issues or missing geometry
In blender press `CTRL+A` and click `Apply Transformations`. Experiment checking `Apply Transform` in export settings.

## Render conflict
In-game example:  

![render conflict](https://user-images.githubusercontent.com/7255464/98731504-0f435880-235b-11eb-808c-00f71d731944.png)

In-editor example:  

<img src="https://user-images.githubusercontent.com/7255464/98731625-3bf77000-235b-11eb-95c3-ba827cadd299.png" alt="editor conflict" width="500" height="500">

Observe that two separate objects are overlapping each other. Solve this by adding more vertices to the objects and connecting the vertices together:

<img src="https://user-images.githubusercontent.com/7255464/98731647-431e7e00-235b-11eb-91cc-d437566b2322.png" alt="editor conflict" width="500" height="500">