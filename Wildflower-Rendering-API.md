The Wildflower Rendering API is a WebSocket API that a Wildflower Rendering Client should use to communicate with the Wildflower server. The default Wildflower Rendering Client is Wildflower Web, which is a web application served by the Wildflower Server itself, though it is possible that others could implement their own Rendering Clients by following the conventions of the WebSocket API described below.

## Connecting to Rendering Endpoints
When a Session is opened with each of the Wildflower Rendering Endpoints, the first message sent to the endpoint must be the `Client` itself. Following that, the API interactions are as follows:

## Rendering Endpoints
**/viewport**  
`Viewport` → ` `  
This endpoint should be used to set the current viewport of the Rendering Client

**/entity**  
` ` → `RenderableEntity (stream)`  
This endpoint will broadcast the set of Entities which are visible in the viewport of this Rendering Client. 

**/terrain**  
` ` → `TerrainTile (stream)`  
This endpoint will broadcast the set of TerrainTiles which are visible in the viewport of this Rendering Client.

## On Streamed Endpoints
Endpoints which are marked with `(stream)` will broadcast messages consisting of their JSON type **or** a blank message indicating that the client should clear its list of that type. This is done instead of having the endpoints send JSON Arrays in order to keep message sizes under the limit of `2^16` characters.

## JSON Schema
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