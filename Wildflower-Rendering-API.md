The Wildflower Rendering API is a WebSocket API that a Wildflower Rendering Client should use to communicate with the Wildflower server. The default Wildflower Rendering Client is Wildflower Web, which is a web application serverd by the Wildflower Server itself, though it is possible that others could implement their own Rendering Clients by following the conventions of the WebSocket API described below.

## Connecting to Rendering Endpoints
The Wildflower Server expects that a Rendering Client identify itself via a UUID, which should be the first message sent to each of the Wildflower WebSocket API endpoints.

## Rendering Endpoints
**/viewport**  
`Viewport` → ` `  
This endpoint should be used to set the current viewport of the Rendering Client

**/entity**  
` ` → `RenderableEntity (stream)`  
This endpoint will broadcast the set of Entities which are visible in the viewport of this Rendering Client. 

## JSON Schema
`Vector2f` is a two-vector with floating point values.
```
{
    x: number,
    y: number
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