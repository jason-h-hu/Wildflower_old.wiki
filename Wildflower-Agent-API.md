The Wildflower Agent API is a HTTP API which Agents can use to communicate with the Wildflower Server in order to control a Creature, and observe the world.

## Endpoints
**POST /creature**  
`Vector2f` → `Creature`

Adds a new Creature to the world, returns that creature. The Creature's id can now be used in other API endpoints to control the Creature, or observe the world from its perspective.

**GET /creature/:id**  
` ` → `Creature`

Retrieves information about a Creature with a specific id

**GET /creature/:id/observation**  
` ` → `Observation`

Retrieves a new Observation generated from the perspective of the Creature with a specific id.

**POST /creature/:id/move**  
`Vector2f` → ` `

Applies a force to the body of a Creature with a specific Id.

## JSON Schema
`Vector2f` is a two-vector with floating point values.
```
{
    x: number,
    y: number
}
```

`Creature` is all of the information about a *Creature* which is available to an Agent.
```
{
    id: string,
    position: Vector2f,
    timeOfBirth: number,
    isAlive: boolean,
    timeOfDeath: number
}
```

`Shape` is a region of 2D space. `type` may be `"circle"`, `"polygon"` or `"compound"`. Only relevant params are defined.
```
{
    type: string,
    vertices: Vector2f[],
    center: Vector2f,
    radius: number,
    components: Shape[]
}
```

`Observation` is a view of the world within a Creature's vision cone.
```
{
    creatures: CreatureObservation[]
}
```

`CreatureObservation` is what is visible about one Creature to another Creature
```
{
    location: Vector2f,
    hitBox: Shape
}
```
