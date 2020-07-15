# Subgraph

``` swift
@dynamicMemberLookup public struct Subgraph: Hashable
```

## Inheritance

`Hashable`

## Nested Type Aliases

### `Fragment`

``` swift
typealias Fragment = SubgraphBuilder.Fragment
```

## Initializers

### `init(id:)`

``` swift
public init(id: String? = nil)
```

### `init(id:_:)`

``` swift
public init(id: String? = nil, _ builder: () -> SubgraphMember)
```

## Properties

### `id`

``` swift
var id: String?
```

### `nodes`

``` swift
var nodes: [Node]
```

### `edges`

``` swift
var edges: [Edge]
```

### `attributes`

``` swift
var attributes: Attributes
```

### `isEmpty`

Returns whether the subgraph is empty.

``` swift
var isEmpty: Bool
```

A subgraph is considered to be empty if it
has no edges,
has no nodes with attributes, and
has no attributes itself.

## Methods

### `append(_:)`

``` swift
public mutating func append(_ node: @autoclosure () -> Node)
```

### `append(_:)`

``` swift
public mutating func append(_ edge: @autoclosure () -> Edge)
```

### `append(_:)`

``` swift
private mutating func append(_ fragment: Fragment)
```

### `append(typeErased:)`

``` swift
private mutating func append(typeErased member: SubgraphMember)
```
