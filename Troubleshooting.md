### Table of Contents
1. [Karts driving through surfaces or driving onto walls](#karts-driving-through-surfaces-or-driving-onto-walls)
2. [Index out of range error](#index-out-of-range-error)
3. [Scaling issues or missing geometry](#scaling-issues-or-missing-geometry)
4. [Render conflicts](#render-conflicts)

## Karts driving through surfaces or driving onto walls
This issue arises when transferring karts to new geographical objects. Karts stick continuously to their current surface object. Transferring to new geography requires the beginning of a new object running parallel to the old object or an aerial maneuver (ex. a jump).

Examples:

The first example below will result in karts ignoring the ramp. They will drive through the ramping geography keeping to the current racing surface. The second example displays good modelling for Mario Kart 64 because the original geographical object ends when the ramp begins. In other words, when a kart drives into the ramp the game will only have one option to use for ground; the ramp.  

<img src="https://user-images.githubusercontent.com/7255464/121465463-18d58300-c973-11eb-8082-39ad59dce8e7.png" alt="perpendicular walls" height="500">  

This variation of the first example does not constitute good practice either. It will also result in the kart sticking to the original ground and not transferring to the ramp.  
<img src="https://user-images.githubusercontent.com/7255464/121465470-1a9f4680-c973-11eb-982c-846703483c8a.png" alt="perpendicular walls" width="436">  
The harsh angle of this wall will likely work as intended. However, it may result in unknown behaviour and as such is not good practice.  
<img src="https://user-images.githubusercontent.com/7255464/121465485-1ffc9100-c973-11eb-95a7-d5ab3168a99d.png" alt="perpendicular walls" width="436">  

The two examples below constitute good modelling practices.  
<img src="https://user-images.githubusercontent.com/7255464/121467024-9601f780-c975-11eb-9ba0-f35f27e85661.png" alt="perpendicular walls" width="436">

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