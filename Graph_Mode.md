# Graph.Mode

Technique for optimizing the layout. For neato, if mode is "major", neato uses stress majorization. If mode is "KK", neato uses a version of the gradient descent method. The only advantage to the latter technique is that it is sometimes appreciably faster for small (number of nodes `<` 100) graphs. A significant disadvantage is that it may cycle.
There are two experimental modes in neato, "hier", which adds a top-down directionality similar to the layout used in dot, and "ipsep", which allows the graph to specify minimum vertical and horizontal distances between nodes. (See the sep attribute.)

``` swift
public enum Mode
```

For sfdp, the default mode is "spring", which corresponds to using a spring-electrical model. Setting mode to "maxent" causes a similar model to be run but one that also takes into account edge lengths specified by the "len" attribute.

## Inheritance

`String`

## Enumeration Cases

### `major`

``` swift
case major
```

### `kk`

``` swift
case kk
```

### `hier`

``` swift
case hier
```

### `ipsep`

``` swift
case ipsep
```

### `spring`

``` swift
case spring
```

### `maxent`

``` swift
case maxent
```
