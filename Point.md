# Point

``` swift
public struct Point: Hashable
```

## Inheritance

[`DOTRepresentable`](/DOTRepresentable), `Hashable`

## Initializers

### `init(x:y:z:)`

``` swift
public init(x: Double, y: Double, z: Double? = nil)
```

## Properties

### `x`

``` swift
var x: Double
```

### `y`

``` swift
var y: Double
```

### `z`

``` swift
var z: Double?
```

### `fixed`

``` swift
var fixed: Bool
```

## Methods

### `representation(in:)`

``` swift
func representation(in graph: Graph) -> String?
```
