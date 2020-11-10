This guide is a work-in-progress and is not currently usable.
Measurements are in blender points. To convert to 3DSMax measurements multiply by 100.
Guide made in Blender 2.9.

## Table of Contents
1. [Pre-requisites](#Pre-requisites)
2. [Limitations](#Limitations)
3. [Extended Track Details](#Extended-Track-Details)
4. [Graphics Editor Differences](#Graphics-Editor-Differences)
5. [Recommended Scene Collection layout](#Recommended-Scene-Collection-layout)

## Pre-requisites:  
* Blender
* Access to OverKart 64 on [Discord](https://discord.gg/NNkQSz9)
* Tarmac 64, available in the #toolkit-download text-channel

## Limitations:  
* Maximum 800 path markers.
* Roughly 6000 triangles, 1200 per player.
* Maximum 15 UV vertices per triangle (applies to textures not vert geometry)
* Triangles that are too long will crash the Tarmac 64 geometry compiler.
* A track should be a complete circle to prevent crashing when the game camera floats past geometry into empty space.

## Extended track details
Startling line banner width: 
* 1.75 points.

Track widths:
* Wide: 1.5 points to 2.7 points.
* Medium: 1.5 points to 1 point.
* Narrow: 1 point to 0.5.*

*The AI will struggle to navigate sharp corners at narrow track widths

## Graphics Editor Differences
In 3DSMax the operator can merge the vertices of differing objects. In blender this is not possible. Instead, the user must place vertices directly on-top of each other. A simple method to achieve this is to use the magnet button in vertex mode (Shortcut: Shift Tab) this will allow dragging vertices together. Objects not connected together by vertex can result in karts falling through the geometry. Karts stick continuously to the current geometry object until they are airborne wherein it chooses the landed on geometry to stick to.  

<img src="https://user-images.githubusercontent.com/7255464/98733002-1ec3a100-235d-11eb-98cb-8ccc7ed6036d.png" alt="magnet menu" width="200">

## Recommended Scene Collection layout

	Scene Collection
	├── Section 1: A folder containing level geometry
	│   └── Meshes: Named: <surface>_part<number> `ex. 1_part3`
	├── Section 2: More level geometry
	├── Section 3: More level geometry
	├── Section 4: More level geometry
	├── Section 5: More level geometry
	├── Section 6: More level geometry
	├── Objects: A folder containing level objects
	│   ├── itemboxes: A folder containing itemboxes
	│   └── trees: A folder containing trees
	│   └── piranha: A folder containing piranha plants
	├── Path: A folder containing the AI path.
	│   └── BezierCurve: The AI path object
	├── Rendering: A folder containing cameras and lighting
	│   ├── Camera: For creating the in-game preview
	└── └── Sun: Lights the scene
*Requires the new blender script

The scene collection can have as many sections as needed. All geometry may be in Section 1 with no other sections. Multiple sections allows separating parts of the map into section views to increase performance.
