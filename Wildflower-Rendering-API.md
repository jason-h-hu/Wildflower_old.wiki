The Wildflower Rendering API is a WebSocket API that a Wildflower Rendering Client should use to communicate with the Wildflower server. The default Wildflower Rendering Client is Wildflower Web, which is a web application served by the Wildflower Server itself, though it is possible that others could implement their own Rendering Clients by following the conventions of the WebSocket API described below.

## Connecting to Rendering Endpoints
When a Session is opened with each of the Wildflower Rendering Endpoints, the first message sent to the endpoint must be the `Client` itself. Following that, the API interactions are as follows:

## Rendering Endpoints
**/viewport**  
`Viewport` → ` `  
This endpoint should be used to set the current viewport of the Rendering Client

**/entity**  
` ` → `ItemUpdate<RenderableEntity>`  
This endpoint will broadcast the set of Entities which are visible in the viewport of this Rendering Client. 

**/terrain**  
` ` → `ItemUpdate<TerrainTile>`  
This endpoint will broadcast the set of TerrainTiles which are visible in the viewport of this Rendering Client.

## JSON Schema
`ItemUpdate<T>` contains information about modifying a `T`. `change = {ADD, UPDATE, REMOVE}`
```
{
    change: string,
    item: T
}
```

`Vector2f` is a two-vector with floating point values.
```
{
    x: number,
    y: number
}
```

`Client` is a representation of a Rendering Client. `id` must be a UUID.
```
{
   id: string,
   viewport: Viewport
}
```

`Viewport` is a rectangular, axis-aligned region of the Wildflower world
```
{
    upperLeft: Vector2f,
    lowerRight: Vector2f
}
```

`RenderableEntity` is the data available to Rendering Clients about an entity
```
{
    location: Vector2f
}
```

`TerrainTile` is a 2D axis aligned rectangular section of the world's terrain.
```
{
    index: Vector2f,
    xCount: number,
    yCount: number,
    gap: number
    terrain: number[][]
}
```
`index` is the position of this tile in the array of all tiles, so is a vector of two integers. The actual world position of the tile can be computed as 
```
L = (index.x * gap * xCount, index.y * gap * yCount)
```
A visual
```
                   |= gap =|
                   |======== xCount =======| 
         L // ---> 0 - - - 0 - - - 1 - - - 1 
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