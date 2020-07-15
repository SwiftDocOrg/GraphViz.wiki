# DOTEncoder

Creates DOT language representations of GraphViz graphs.

``` swift
public struct DOTEncoder
```

For more information about the DOT language,
see <https://www.graphviz.org/doc/info/lang.html>.

## Initializers

### `init()`

Creates a new DOT encoder.

``` swift
public init()
```

## Properties

### `indentation`

The number of spaces used for indentation; `2` by default.

``` swift
var indentation: Int
```

### `statementDelimiter`

The delimiter used for statements.

``` swift
var statementDelimiter: Delimiter?
```

### `attributeDelimiter`

The delimiter used for attributes.

``` swift
var attributeDelimiter: Delimiter?
```

### `omitEmptyNodes`

Whether to omit node statements that comprise only an ID.

``` swift
var omitEmptyNodes: Bool
```

### `shared`

``` swift
let shared
```

## Methods

### `encode(_:)`

Encode the specified graph in DOT language.

``` swift
public static func encode(_ graph: Graph) -> String
```

#### Parameters

  - graph: - graph: The graph to represent.

#### Returns

The DOT language representation.

### `encode(_:)`

Encode the specified graph in DOT language.

``` swift
public func encode(_ graph: Graph) -> String
```

#### Parameters

  - graph: - graph: The graph to represent.

#### Returns

The DOT language representation.

### `encode(_:in:)`

``` swift
func encode(_ subgraph: Subgraph, in graph: Graph) -> String
```

### `encode(_:in:)`

``` swift
func encode(_ node: Node, in graph: Graph) -> String?
```

### `encode(_:in:)`

``` swift
func encode(_ edge: Edge, in graph: Graph) -> String
```

### `encode(_:in:)`

``` swift
func encode(_ attributes: Graph.Attributes, in graph: Graph) -> [String]
```

### `encode(_:in:)`

``` swift
func encode(_ attributes: Subgraph.Attributes, in graph: Graph) -> [String]
```

### `encode(_:in:)`

``` swift
func encode(_ attributes: Node.Attributes, in graph: Graph) -> String?
```

### `encode(_:in:)`

``` swift
func encode(_ attributes: Edge.Attributes, in graph: Graph) -> String?
```

### `encode(_:in:)`

``` swift
private func encode(_ attributes: [String: Any], in graph: Graph) -> [String]?
```

### `escape(_:)`

``` swift
private func escape(_ string: String) -> String
```
