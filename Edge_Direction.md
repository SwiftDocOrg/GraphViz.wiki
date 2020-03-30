# Edge.Direction

``` swift
public enum Direction
```

## Inheritance

`Hashable`, `String`

## Nested Types

[`Edge.Direction.Edge.Arrow`](Edge_Direction_Edge_Arrow)

## Initializers

## init(from:to:direction:)

``` swift
public init(from: Node, to: Node, direction: Direction? = nil)
```

## init(from:to:direction:)

``` swift
public init(from: Node.ID, to: Node.ID, direction: Direction? = nil)
```

## Properties

## direction

``` swift
var direction: Direction?
```

> Sets the edge type for drawing arrowheads (not for ranking purposes).

## attributes

``` swift
var attributes: Attributes = .init()
```
