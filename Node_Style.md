# Node.Style

``` swift
public enum Style
```

## Inheritance

[`DOTRepresentable`](/DOTRepresentable), `Hashable`

## Enumeration Cases

### `solid`

``` swift
case solid
```

### `dashed`

``` swift
case dashed
```

### `dotted`

``` swift
case dotted
```

### `bold`

``` swift
case bold
```

### `rounded`

``` swift
case rounded
```

### `diagonals`

``` swift
case diagonals
```

### `filled`

``` swift
case filled(: Color)
```

### `striped`

``` swift
case striped(: [Color])
```

### `wedged`

``` swift
case wedged(: [Color])
```

### `compound`

``` swift
case compound(: [Style])
```

## Methods

### `representation(in:)`

``` swift
func representation(in graph: Graph) -> String?
```
