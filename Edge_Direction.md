# Edge.Direction

``` swift
public enum Direction
```

## Inheritance

`Hashable`, `String`

## Nested Types

[`Edge.Direction.Edge.Arrow`](Edge_Direction_Edge_Arrow)

## Enumeration Cases

## backward

``` swift
case backward
```

## both

``` swift
case both
```

## forward

``` swift
case forward
```

## none

``` swift
case none
```

## Initializers

## init(from:to:direction:)

``` swift
public init(from: Node.ID, to: Node.ID, direction: Direction? = nil)
```

## init(from:to:direction:)

``` swift
public init(from: Node, to: Node, direction: Direction? = nil)
```

## Properties

## attributes

``` swift
var attributes: Attributes = .init()
```

## direction

``` swift
var direction: Direction?
```

> Sets the edge type for drawing arrowheads (not for ranking purposes).
