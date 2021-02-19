This guide was designed around Blender 2.9 and a feature that has not been implemented. Use this as a guide only and not an instructional manual.
Measurements are in blender points. To convert to 3DSMax multiply measurements by 100.

[Template blender project 436KB](https://github.com/DeadHamster35/Tarmac64/files/5520916/Starting.zip)

## Table of Contents
1. [Pre-requisites](#Pre-requisites)
2. [Limitations](#Limitations)
3. [Track Details](#Track-Details)
4. [Recommended Scene Collection layout](#Recommended-Scene-Collection-layout)
5. [3DSMax vs Blender](#3DSMax-vs-Blender)
6. [Pathing](#Pathing)
7. [Course Master Objets](#Course-Master-Objects)
8. [Collision Surface Types](#Collision-Surface-Types)
9. [Export Settings](#Export-Settings)

## Pre-requisites:  
* Blender
* Access to OverKart 64 on [Discord](https://discord.gg/NNkQSz9)
* Tarmac 64, available in the #toolkit-download text-channel

## Limitations:  
* Maximum 800 path markers.
* Maximum ~6000 triangles, 1500 per player. Perhaps unlimited in emulator.
* Maximum 15 UV vertices per triangle (applies to textures not vert geometry)
* Triangles that are too long will crash the Tarmac 64 geometry compiler.
* Texture dimensions require powers of 2 of 32x32. (32x64, 64x64, 32x96, 96x64, etc.)
* Transparent textures require a 1-bit alpha on a 32x32 texture.
* A track should be a complete circle to prevent crashing when the game camera floats past geometry into empty space.

## Track Details
Starting line banner width: 
* 1.75 points.  

Maximum level boundaries:
* Geometry coordinates use int16. This means the level boundaries are at -+32,767.

Track widths:
* Wide: 1.5 points to 2.7 points.
* Medium: 1.5 points to 1 point.
* Narrow: 1 point to 0.5.*

*The AI will struggle to navigate sharp corners at narrow track widths

## Recommended Scene Collection layout

	Scene Collection
	├── Section 1: A collection containing level geometry
	│   └── Meshes: Named: <surface>_part<number> `ex. 1_part3`
	├── Section 2: More level geometry
	├── Section 3: More level geometry
	├── Section 4: More level geometry
	├── Section 5: More level geometry
	├── Section 6: More level geometry
	├── Itemboxes: A collection containing itemboxes
	├── Trees: A collection containing trees
	├── Piranha: A collection containing piranha plants
	├── Path: A collection containing the AI path.
	│   └── BezierCurve: The AI path object
	├── Rendering: A collection containing cameras and lighting
	│   ├── Camera: For creating the in-game preview
	└── └── Sun: Lights the scene
*A collection acts akin to a folder  
*Requires the new edition of the blender script by MegaMech
<p align="left">
<img align="right" src="https://user-images.githubusercontent.com/7255464/98769984-61f23400-239e-11eb-949a-3b5b9d0db5b7.png" alt="Scene collection" width="200">  
Create as many geometry holding section collections as required. The OK64.POP script processes them all automatically. All geometry may be in Section 1 with no other sections. Multiple sections allows separating parts of the map into section views to increase performance. Review the [[Blender Script|Blender-Script-and-OK64.POP]] article for more information.
It is okay to sort this list in a differing manner or place collections in other collections.
</p> 


## 3DSMax vs Blender
<p align="left">
<img align="right" src="https://user-images.githubusercontent.com/7255464/98733002-1ec3a100-235d-11eb-98cb-8ccc7ed6036d.png" alt="magnet menu" width="200">
In 3DSMax the operator can merge the vertices of differing objects. In blender this is not possible. Instead, the user must place vertices directly on-top of each other. A simple method to achieve this is to use the magnet button in vertex mode (Shortcut: Shift Tab) this will allow dragging vertices together. Objects not connected together by vertex can result in karts falling through the geometry. Karts stick continuously to the current geometry object until they are airborne wherein it chooses the landed on geometry to stick to.  
</p>  


## Pathing

The BezierCurve is used to generate AI Pathing, without a BezierCurve Lakitu will not place racers on the track and the AI racers will not know where to go. The visible wire that follows along path markers (data points) does not effect anything. However, the path markers must be properly positioned near the center of the track akin to below:  
<img src="https://user-images.githubusercontent.com/7255464/98750619-a9b39400-237b-11eb-815b-663d5cdd7bb7.png" alt="magnet menu" width="600">  
Fig2. Left, object mode. Right, edit mode.

One method of aligning path markers quickly is to use the top-down viewport with the magnet-to-faces mode enabled.

## Course Master Objects

Geometry placed in this collection allows visual rendering with no collision.

## Collision Surface Types

Colouring vertices the following colours will set those actions for that area.

```
153, 0, 153 - Player tumbles
0, 153, 153 - No collision
255, 0, 0 - Darkens the player
230, 204, 0 - Out of bounds
```

## Export Settings

Setting Up to `Z Up` and Forward to `Y Forward` is required. `Apply Transform` may be required. `Apply Modifiers` can be left checked as it will do nothing if no modifiers have been added to objects.

Blender 2.9  
<img src="https://user-images.githubusercontent.com/7255464/98765835-23f41080-239c-11eb-9a88-b6b9213ca6c2.png" alt="Export Settings" width="700">