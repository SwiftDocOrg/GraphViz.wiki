# Edge

An edge between two nodes.

``` swift
@dynamicMemberLookup public struct Edge: Hashable
```

## Inheritance

`Hashable`

## Initializers

### `init(from:to:direction:)`

``` swift
public init(from: Node, to: Node, direction: Direction? = nil)
```

### `init(from:to:direction:)`

``` swift
public init(from: Node.ID, to: Node.ID, direction: Direction? = nil)
```

## Properties

### `from`

``` swift
var from: Node.ID
```

### `to`

``` swift
var to: Node.ID
```

### `direction`

``` swift
var direction: Direction?
```

> Sets the edge type for drawing arrowheads (not for ranking purposes).

### `attributes`

``` swift
var attributes: Attributes
```

## Methods

### `<--(lhs:rhs:)`

``` swift
public static func <--(lhs: Edge, rhs: Node) -> [Edge]
```

### `<->(lhs:rhs:)`

``` swift
public static func <->(lhs: Edge, rhs: Node) -> [Edge]
```

### `-->(lhs:rhs:)`

``` swift
public static func -->(lhs: Edge, rhs: Node) -> [Edge]
```

### `---(lhs:rhs:)`

``` swift
public static func ---(lhs: Edge, rhs: Node) -> [Edge]
```
