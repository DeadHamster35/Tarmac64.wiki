This guide is a work-in-progress and is not currently usable.

## Pre-requisites:  
* Blender
* Access to OverKart 64 on [Discord](https://discord.gg/NNkQSz9)
* Tarmac 64, available in the #toolkit-download channel

## Limitations:  
* Maximum 800 path markers.
* Roughly 6000 triangles, 1200 per player.
* Maximum 16 UV vertices per triangle (applies to textures not vert geometry)
* Triangles that are too long will crash the compiler.
* A track should be a complete circle to prevent crashing when the game camera floats past geometry into empty space.

## Extended track details
Track widths:
* Wide: 1.5 points to 2.7 points.
* Medium: 1.5 points to 1 point.
* Narrow: 1 point to 0.5.*

*The AI will struggle to navigate sharp corners at narrow track widths

## Graphics editor differences
In 3DSMax the operator can merge the vertices of differing objects. In blender this is not possible. Instead, the user must place vertices directly on-top of each other. This may be accomplished via the magnet button in vertex mode (Shortcut: Shift Tab).  
<p align="center">
<img src="https://user-images.githubusercontent.com/7255464/98732729-c2608180-235c-11eb-9cdd-17cf231ffbf9.png" alt="magnet menu" width="200">
</p>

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
