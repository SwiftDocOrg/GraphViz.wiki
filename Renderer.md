# Renderer

A GraphViz renderer.

``` swift
public class Renderer
```

> 

## Initializers

### `init(layout:)`

Creates a renderer for the specified layout algorithm.

``` swift
public convenience init(layout: LayoutAlgorithm) throws
```

#### Throws

`CocoaError` if the corresponding GraphViz tool isn't available.

### `init(url:)`

Creates a renderer using the tool at the provided URL.

``` swift
public init(url: URL) throws
```

#### Throws

`CocoaError` if the corresponding tool isn't available.

## Properties

### `url`

The location of the GraphViz tool.

``` swift
let url: URL
```

## Methods

### `render(graph:to:)`

Renders a graph to the specified output format.

``` swift
public func render(graph: Graph, to format: Format) throws -> Data
```

#### Parameters

  - graph: The graph to be rendered.
  - format: The output format.

#### Throws

`CocoaError` if the tool's external process fails.

### `render(dot:to:)`

Renders a DOT-encoded string to the specified output format.

``` swift
public func render(dot: String, to format: Format) throws -> Data
```

#### Parameters

  - dot: A DOT-encoded string to be rendered.
  - format: The output format.

#### Throws

`CocoaError` if the tool's external process fails.
