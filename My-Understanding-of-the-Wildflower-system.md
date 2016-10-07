## HTTP API
**GET /creature**  

Creates a new `Creature` which can now receive observations and perform actions in response to them. Returns `Creature`.

**GET /creature/{id}**

Retrieves information about a `Creature` with a specific `id`

**GET /creature/{id}/observation**

Retrieves a new `Observation` generated from the perspective of the Creature with ID `id`.

**GET /creature/{id}/events**

Retrieves a list of `Event` which have occurred to the creature with id `id` since the last time this was called. 

**POST /creature/{id}/move**

Passes a `Motion` action to the creature with id `id` which will be executed at the beginning of the next world tick. Consumes `Motion`. 

## JSON Schema
`Creature` is all of the information about a *Creature* which is available to an Agent.
```
{
    id: string,
    position: [number, number]
    timeOfBirth: number,
    isAlive: boolean,
    timeOfDeath: number,
    radius: number,
    lineOfSight: Shape
}
```

`Shape` is a region of 2D space representing the area of the world a *Creature* can perceive. `type` may be `"circle"`, `"polygon"` or `"compound"`. Relevant parameters are defined for specific kinds of `Shape`
```
{
    type: string,
    vertices: [number, number][],
    center: [number, number],
    radius: number,
    components: Shape[]
}
```

`Observation` is a limited view of the state of the world within a vision *Shape* around a *Creature*. It contains information about other visibily `Entities`. Right now the world just contains other *Creatures*
```
{
    creatures: CreatureObservation[]
}
```

`CreatureObservation` is what is visible about one `Creature` to another `Creature`
```
{
    location: [number, number],
    hitBox: Shape
}
```

`Event` is some thing that can happen to the `Creature` that an *Agent* might need to be aware of. `type` may be `"collision"`, `"death"`, `"damage"`, `"reproduction"`.
```
{
    type: string,
    time: string
}
```

`Motion` is a physical force applied to the bulk of a creature. 
```
{
   force: [number, number]
}
```