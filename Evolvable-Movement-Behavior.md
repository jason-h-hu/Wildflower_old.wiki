## Representing an Observation
A creature's behavior will be entirely encoded by the manner in which it moves in response to observations of its surrounding terrain and entities. A creature will receive as an observation minimally two sets `T` and `E` of terrain quanta and entities respectively. Quanta of terrain and entities (hereafter also, **observation elements**) can be thought of as dictionaries from property keys to numeric values, for example:

```
terrainQuantum = { sandiness: 0.4, acidity: 0.94, moisture: 0.1 }
entity = { speed: 0.9, mass: 84, energy: 19 }
```

Given an ordering over property keys for both flavors of observation element, they can then be reduced simply to numeric vectors, as:

```
terrainQuantum = [0.4, 0.94, 0.1]
entity = [0.9, 84, 19]
```

This isn't quite complex enough, though. Observation elements, as well as the observing entity, have a position value. By subtracting the two, a vector `v(o, e)` (or, **bearing**) from the observing entity `o` to the observation element `e` can be created. The contents of an observation can thus be expanded to sets `T` and `E` of `(terrain quantum, bearing)` and `(entity, bearing)` tuples respectively. An example observation might look like:

```
{
  T: [
    { bearing: [1, 1], quantum: [0.54, 0.3, 0.19] },
    { bearing: [0, 1], quantum: [0.11, 0.0, 1.0] },
    { bearing: [0, 0], quantum: [0.99, 0.88, 0.44] }
  ],
  E: [
    { bearing: [0.5, 0.5], entity: [0.1, 98, 10] }
  ]
}
```

## Deriving a Heading from Observation
Creature motion should be decided by some function `F : C, O → V` from the space of creature-observation tuples to that of numeric vectors. That is, each observation should induce in a creature a new desired heading. This function `F` should be parametrizable in a way that is easily represented by a numeric vector (or set of vectors) which will serve as the effective **genome** of a creature.

This will be accomplished with two behavior vectors `Mt` and `Me` which encode the creature's response to terrain quanta and entities respectively. `Mt` has the same dimension as that of a terrain quantum, and `Me` that of an entity. For each observed quantum of terrain `(t, b)` and observed entity `(e, b)`, we can derive a response vector with a dot product `(Mt·t)b` or `(Me·e)b` (remembering that `b` is the bearing vector from the observing entity to the observation element) 

Thus the function `F` is defined in terms of `O = (T, E)` (an observation is composed of terrain and entities) and  `C = (Mt, Me)` (a creature's response is composed of a terrain response vector and entity response vector) as:
 
```
F(Mt, Me, T, E) = Σ((Mt·t)b for (t, b) in T) + Σ((Me·e)b for (e, b) in E)
```