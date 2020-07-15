# Node

A single node of the graph.

``` swift
@dynamicMemberLookup public struct Node: Identifiable, Hashable
```

If a node appears inside a record, it has only the both attributes id and label.

## Inheritance

`ExpressibleByStringLiteral`, `Hashable`, `Identifiable`

## Initializers

### `init(_:)`

``` swift
public init(_ id: String)
```

### `init(stringLiteral:)`

``` swift
public init(stringLiteral value: String)
```

## Properties

### `id`

``` swift
var id: String
```

> A unique identifier for a node or a cluster.

Node ids are referenced by the edge attributes from and to, cluster ids by ltail and lhead.

If for a node the attribute label is not defined, the value of the attribute is used.

Strings \[A-Z,a-z,0-9,.,\_\]+

### `attributes`

``` swift
var attributes: Attributes
```

## Methods

### `<--(lhs:rhs:)`

``` swift
public static func <--(lhs: Node, rhs: Node) -> Edge
```

### `<->(lhs:rhs:)`

``` swift
public static func <->(lhs: Node, rhs: Node) -> Edge
```

### `-->(lhs:rhs:)`

``` swift
public static func -->(lhs: Node, rhs: Node) -> Edge
```

### `-->(lhs:rhs:)`

``` swift
public static func -->(lhs: Node, rhs: [Node]) -> Subgraph
```

### `---(lhs:rhs:)`

``` swift
public static func ---(lhs: Node, rhs: Node) -> Edge
```
