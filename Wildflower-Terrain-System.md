The following describes an initial plan for the way the 2D Terrain in Wildflower can be generated. Heavily inspired by Minecraft's terrain generation system, the intention is to use continuous and infinitely sampleable fields of coherent noise representing various terrain features such as ground moisture and temperature to generate arbitrarily sized map-tile like grids which can be used by a rendering client in order to display the terrain. 

## Rendering
### API
The terrain rendering API will consist of a single WebSocket endpoint, `/terrain` which will periodically stream messages of type `TerrainTile[]` in response to the shifting Viewport of the client. The JSON schema for `TerrainTile` is:
```
{
    upperLeft: Vector2f,
    xCount: number,
    yCount: number,
    gap: number
    terrain: number[][]
}
```

```
                   |= gap =|
                   |======== xCount =======| 
 upperLeft // ---> 0 - - - 0 - - - 1 - - - 1 
                   |       |       |       |  
                   |       |       |       |
                   0 - - - 1 - - - 1 - - - 0 <---- // terrain values are defined at
                   |       |       |       |       // the corners of the TerrainTile's
                   |       |       |       |       // grid. Filling in the color in
                   1 - - - 2 - - - 2 - - - 1 <---- // the middle is up to the code
                   |       |       |       |       // of the rendering client itself.
                   |       |       |       |
                   1 - - - 2 - - - 2 - - - 3  
                   |       |       |       |
                   |       |       |       |
                   1 - - - 1 - - - 2 - - - 3
```
This represents a sort of map tile of the world, with the actual terrain information within being stored in the 2D array of numbers within. Each number will be an integer, and will represent a certain kind of terrain (e.g. `0 = grass, 1 = mud, 2 = water, 3 = rock`). It is the responsibility of the specific client to decide how to render this however it chooses.

