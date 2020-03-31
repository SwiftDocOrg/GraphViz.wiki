# DOTEncoder.Delimiter

``` swift
public enum Delimiter
```

## Inheritance

`String`

## Initializers

## init()

Creates a new DOT encoder.

``` swift
public init()
```

## Properties

## statementDelimiter

The delimiter used for statements.

``` swift
var statementDelimiter: Delimiter?
```

## attributeDelimiter

The delimiter used for attributes.

``` swift
var attributeDelimiter: Delimiter?
```

## omitEmptyNodes

Whether to omit node statements that comprise only an ID.

``` swift
var omitEmptyNodes: Bool = true
```

## indentation

The number of spaces used for indentation; `2` by default.

``` swift
var indentation: Int = 2
```

## Methods

## encode(\_:)

Encode the specified graph in DOT language.

``` swift
public static func encode(_ graph: Graph) -> String
```

### Parameters

  - graph: The graph to represent.

### Returns

The DOT language representation.

## encode(\_:)

Encode the specified graph in DOT language.

``` swift
public func encode(_ graph: Graph) -> String
```

### Parameters

  - graph: The graph to represent.

### Returns

The DOT language representation.
