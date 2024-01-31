# Welcome to the ProceduralTerrainGeneration showcase!
![image](https://github.com/EnjoyW0rld/ProceduralTerrainGeneration/assets/94446951/cf592b38-6726-4319-8af7-358e4cc67d3a)

## Introduction
Project was made as final delivery for the "Minor Skilled" at the Saxion University of the Applied Science.
Goal of this project was to study procedural generation. As a final goal I chose to create a scene in Unity with procedurally generated terrain with surface and underground levels.
### Surface level
Surface level consists of two biomes. The first biome uses Perlin noise for generation and has a big height difference, generating a mountain-like appearance. It has steep slopes and pointy tops of the hills. The second biome is way more neutral, it has small bumps with smooth transitions between them and uses Fractal Brownian motion for creation. Biomes are being placed based on the mask map that was generated using Voronoi grid algorithm.