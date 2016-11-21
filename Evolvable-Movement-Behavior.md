## Representing an Observation
A creature's behavior will be entirely encoded by the manner in which it moves in response to observations of its surrounding terrain and entities. A creature will receive as an observation two sets `T` and `E` of terrain quanta and entities respectively. Quanta of terrain and entities (hereafter also, **observation elements**) can be thought of as dictionaries from property keys to numeric values, for example:

```
terrainQuantum = { sandiness: 0.4, acidity: 0.94, moisture: 0.1 }
entity = { speed: 0.9, mass: 84, energy: 19 }
```

Given an ordering over property keys for both flavors of observation element, they can then be reduced simply to numeric vectors, as:

```
terrainQuantum = [0.4, 0.94, 0.1]
entity = [0.9, 84, 19]
```

Observation elements, as well as the observing entity, have a position value. By subtracting the two, a vector `v(o, e)` (or, **heading**) from the observing entity `o` to the observation element `e` can be created. The contents of an observation object will thus be sets of (terrain quantum, heading) and (entity, heading). 