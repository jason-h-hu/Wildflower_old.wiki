## HTTP API
**POST /creature**  

Creates a new `Creature` which can now receive observations and perform actions in response to them. Returns `Creature`.
Accepts `Location`.

**GET /creature/{id}**

Retrieves information about a `Creature` with a specific `id`

**GET /creature/{id}/observation**

Retrieves a new `Observation` generated from the perspective of the Creature with ID `id`.

**GET /creature/{id}/events**

Retrieves a list of `Event` which have occurred to the creature with id `id` since a `Time` passed.

**POST /creature/{id}/move**

Passes a `Motion` action to the creature with id `id` which will be executed at the beginning of the next world tick. Consumes `Motion`. 

## JSON Schema
`Creature` is all of the information about a *Creature* which is available to an Agent.
```
{
    id: string,
    position: {
        x: number,
        y: number
    },
    timeOfBirth: number,
    isAlive: boolean,
    timeOfDeath: number
}
```

`Shape` is a region of 2D space representing the area of the world a *Creature* can perceive. `type` may be `"circle"`, `"polygon"` or `"compound"`. Relevant parameters are defined for specific kinds of `Shape`
```
{
    type: string,
    vertices: {
        x: number,
        y: number
    }[],
    center: {
        x: number,
        y: number
    },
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
    location: {
        x: number,
        y: number
    },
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
   force: {
        x: number,
        y: number
    }
}
```

`Location` is a point in the world.
```
{
    location: {
        x: number,
        y: number
    }
}
```
## An Example Python Agent
This agent attempts to run away from everything by moving away from the average position of all entities it can observe
```
import requests

def api(endpoint):
    return 'http://wildflower.host/api/%s' % endpoint

while True:
    creature = requests.get(api('creature')).json()
    
    while creature['isAlive']:
        observation = requests.get(api(creature/%s/observation' % creature['id'])).json()
        num_creatures_observed = len(observation['creatures'])
        
        if num_creatures_observed > 0:
            observed_creature_positions = [
                creature_obs['location'] 
                for creature_obs in observation['creatures']]

            observed_creature_position_sum = reduce(
                lambda (x1, y1), (x2, y2): (x1 + x2, y1 + y2), 
                creature_positions, 
                (0, 0))

            observed_creature_avg_position = (
                 observed_creature_position_sum[0] / num_creatures_observed, 
                 observed_creature_position_sum[1] / num_creatures_observed)
            
            my_position = creature['location']
            away_direction = (
                 my_position[0] - observed_creature_avg_position[0], 
                 my_position[1] - observed_creature_avg_position[1])
            
            move_data = { 'force': list(away_direction) }
            requests.post(api(creature/%s/move' % creature['id']), json=move_data)
            
            creature = requests.get(api(creature/%s' % creature['id']))

```