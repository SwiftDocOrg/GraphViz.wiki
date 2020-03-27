# DOTEncoder.Delimiter

``` swift
public enum Delimiter
```

## Inheritance

`String`

## Enumeration Cases

## comma

``` swift
case comma
```

## semicolon

``` swift
case semicolon
```

## Initializers

## init()

Creates a new DOT encoder.

``` swift
public init()
```

## Properties

## attributeDelimiter

The delimiter used for attributes.

``` swift
var attributeDelimiter: Delimiter?
```

## indentation

The number of spaces used for indentation; `2` by default.

``` swift
var indentation: Int = 2
```

## omitEmptyNodes

Whether to omit node statements that comprise only an ID.

``` swift
var omitEmptyNodes: Bool = true
```

## statementDelimiter

The delimiter used for statements.

``` swift
var statementDelimiter: Delimiter?
```

## Methods

## encode(\_:)

Encode the specified graph in DOT language.

``` swift
public func encode(_ graph: Graph) -> String
```

### Parameters

  - graph: The graph to represent.

### Returns

The DOT language representation.

## encode(\_:)

Encode the specified graph in DOT language.

``` swift
public static func encode(_ graph: Graph) -> String
```

### Parameters

  - graph: The graph to represent.

### Returns

The DOT language representation.
