# Welcome to the ProceduralTerrainGeneration showcase!
![image](https://github.com/EnjoyW0rld/ProceduralTerrainGeneration/assets/94446951/cf592b38-6726-4319-8af7-358e4cc67d3a)

## Introduction
The project was made as the final delivery for the "Minor Skilled" at the Saxion University of Applied Science. The goal of this project was to study procedural generation. As a final goal, I chose to create a scene in Unity with procedurally generated terrain with surface and underground levels.

The showcase video could be seen [here](https://www.youtube.com/watch?v=zQuQdygsYbA)
### Surface level
The surface level consists of two biomes. The first biome uses Perlin noise for generation and has a big height difference, generating a mountain-like appearance. It has steep slopes and pointy tops of the hills. The second biome is way more neutral, it has small bumps with smooth transitions between them and uses Fractal Brownian motion for creation. Biomes are being placed based on the mask map that was generated using the Voronoi grid algorithm.
### Underground level
Caves are being located through all the depth of the underground level and are being generated using multiple approaches. First, it is utilizing 3D Perlin noise to create different isolated caves. Second, it has an algorithm called “L-tree algorithm” which is used to create a cave system that would start from the ground level and go deeper creating more sleeves and twisted paths.
![image](https://github.com/EnjoyW0rld/ProceduralTerrainGeneration/assets/94446951/78263087-aeb3-41be-bbc9-131e757443c6)
## Optimisation
In project are used compute shaders to lower the calculation time of the generation algorithm. Compute shader is calculating both surface and cave levels. This allowed to to make computation 6 times faster on average.  
## Scripts
Bellow will be listed main scripts (in bold) used in the project with some of the core functions (in italic)

**MarchingCubes.cs** - provides all the necessary functions to create a mesh from a 3 dimensional grid of floats or ints
* _GetMeshMarchingCubes(int[,,] grid)_ - Returns mesh build based on the passed in grid values
* _GetDataMarchingCubes(int[,,] grid)_ - Returns lists with vertices positions and faces building order based on the value passed in the grid

**CaveLTree.cs** - functions to create a consistent cave system and utilities for easy modification of the points on the grid
  * _CreateCave(...)_ - function takes grid as one of the arguments and writes generated cave into it
  * _DrawLine(...)_ - used fill in the surface between two points with values that represent solid ground. Writes result to the passed grid

**BiomesManager.cs** - generates and allows to sample texture created using Voronoi grid algorithm
 * _GetBiomeFloatNum(Vector3 sample)_ - return value between 0 and 1 based on the passed position. Returned value is being determined on the generated texture

**PropsPlacer.cs** - used to place misc objects on the surface of the terrain
 * _PlaceObjects(...)_ - Randomly places designated amount of objects, type of object being placed depends on the biome it is placed in

**SmoothedTerrain.cs** - General script invoking all the generative functions and instantiates calculated mesh
 * _GenerateSurfaceAndCave()_ - function responsible for generating surface and cave levels

**TerrainGridCreation.compute** - compute shader with Perlin noise and FBM functions
 * _CSMain(uint3 id : SV_DispatchThreadID)_ - the only kernel in the shader, generates surface and isolated caves, writes calculated result in float compute buffer
