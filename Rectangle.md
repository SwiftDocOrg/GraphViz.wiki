# Rectangle

"%f,%f,%f,%f" The rectangle llx,lly,urx,ury gives the coordinates, in points, of the lower-left corner (llx,lly) and the upper-right corner (urx,ury).

``` swift
public struct Rectangle: Hashable
```

## Inheritance

[`DOTRepresentable`](/DOTRepresentable), `Hashable`

## Initializers

### `init(origin:size:)`

``` swift
public init(origin: Point, size: Size)
```

## Properties

### `origin`

``` swift
var origin: Point
```

### `size`

``` swift
var size: Size
```

## Methods

### `representation(in:)`

``` swift
func representation(in graph: Graph) -> String?
```
