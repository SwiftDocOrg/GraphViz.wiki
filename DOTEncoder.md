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
var indentation: Int = 2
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
var omitEmptyNodes: Bool = true
```

## Methods

### `encode(_:)`

Encode the specified graph in DOT language.

``` swift
public static func encode(_ graph: Graph) -> String
```

#### Parameters

  - graph: The graph to represent.

#### Returns

The DOT language representation.

### `encode(_:)`

Encode the specified graph in DOT language.

``` swift
public func encode(_ graph: Graph) -> String
```

#### Parameters

  - graph: The graph to represent.

#### Returns

The DOT language representation.
