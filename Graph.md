# Graph

``` swift
@dynamicMemberLookup public struct Graph: Equatable
```

## Inheritance

`Equatable`

## Initializers

### `init(directed:strict:)`

Creates a graph.

``` swift
public init(directed: Bool = false, strict: Bool = false)
```

#### Parameters

  - directed: Whether the graph is directed; `false by default`.
  - strict: Whether the graph is strict; `false` by default.

### `init(directed:strict:_:)`

``` swift
public init(directed: Bool = false, strict: Bool = false, _ builder: () -> GraphMember)
```

## Properties

### `directed`

Whether the graph is directed.

``` swift
var directed: Bool
```

### `strict`

Whether the graph is strict.

``` swift
var strict: Bool
```

### `id`

The id of the graph, is any.

``` swift
var id: String? = nil
```

### `subgraphs`

Subgraphs contained by the graph.

``` swift
var subgraphs: [Subgraph] = []
```

### `nodes`

Nodes contained by the graph.

``` swift
var nodes: [Node] = []
```

### `edges`

Edges contained by the graph.

``` swift
var edges: [Edge] = []
```

### `isEmpty`

Returns whether the graph is empty.

``` swift
var isEmpty: Bool
```

A graph is considered to be empty if it
has no subgraphs,
has no edges,
has no nodes with attributes, and
has no attributes itself.

### `attributes`

``` swift
var attributes: Attributes
```

## Methods

### `append(_:)`

``` swift
public mutating func append(_ subgraph: Subgraph)
```

### `append(contentsOf:)`

``` swift
public mutating func append<S>(contentsOf subgraphs: S) where S.Element == Subgraph, S: Sequence
```

### `append(_:)`

``` swift
public mutating func append(_ node: Node)
```

### `append(contentsOf:)`

``` swift
public mutating func append<S>(contentsOf nodes: S) where S.Element == Node, S: Sequence
```

### `append(_:)`

``` swift
public mutating func append(_ edge: Edge)
```

### `append(contentsOf:)`

``` swift
public mutating func append<S>(contentsOf edges: S) where S.Element == Edge, S: Sequence
```

### `render(using:to:with:)`

Renders the graph using the specified layout algorithm to the desired output format.

``` swift
public func render(using layout: LayoutAlgorithm, to format: Format, with options: Renderer.Options = []) throws -> Data
```

#### Parameters

  - layout: The layout algorithm.
  - format: The output format.
  - options: The rendering options.

#### Throws

`CocoaError` if the corresponding GraphViz tool isn't available.
