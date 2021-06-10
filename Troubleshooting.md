### Table of Contents
1. [Driving through surfaces](#karts-drive-through-surface-or-drives-on-a-wall)
2. [Index out of range error](#index-out-of-range-error)
3. [Scaling issues or missing geometry](#scaling-issues-or-missing-geometry)
4. [Render conflicts](#render-conflicts)

## Karts drive through surface or drives on a wall
This issue normally relates to transferring karts to new geographical objects. Kart's stick continuously to their current geographical object. Transferring to new geography requires the beginning of a new object running parallel to the old object or an aerial maneuver (ex. a jump).

Examples:

This first example should work as a wall since it is perpendicular enough. However, this is not the best practice and can result in unknown behaviour. In the second example, the kart will likely drive through the wall.

<img src="https://user-images.githubusercontent.com/7255464/121463360-2426af80-c96f-11eb-8e55-68284555ac24.png" alt="perpendicular walls" height="500">

The following approach to modelling geography is the best practice:  
<img src="https://user-images.githubusercontent.com/7255464/121463363-2557dc80-c96f-11eb-9f6f-4047f9419e0c.png" alt="perpendicular walls" height="500">

## Index out of range error

Normally due to a triangle being too long. Try splitting the longest triangles into multiple triangles.

## Scaling issues or missing geometry
In blender press `CTRL+A` and click `Apply Transformations`. Experiment checking `Apply Transform` in export settings.

## Render conflicts
In-game example:  

![render conflict](https://user-images.githubusercontent.com/7255464/98731504-0f435880-235b-11eb-808c-00f71d731944.png)

In-editor example:  

<img src="https://user-images.githubusercontent.com/7255464/98731625-3bf77000-235b-11eb-95c3-ba827cadd299.png" alt="editor conflict" width="500" height="500">

Observe that two separate objects are overlapping each other. Solve this by adding more vertices to the objects and connecting the vertices together:

<img src="https://user-images.githubusercontent.com/7255464/98731647-431e7e00-235b-11eb-91cc-d437566b2322.png" alt="editor conflict" width="500" height="500">