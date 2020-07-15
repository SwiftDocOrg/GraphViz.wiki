# Color

``` swift
public indirect enum Color
```

## Inheritance

[`DOTRepresentable`](/DOTRepresentable), `ExpressibleByStringLiteral`, `Hashable`

## Initializers

### `init(stringLiteral:)`

``` swift
public init(stringLiteral value: String)
```

## Enumeration Cases

### `transparent`

``` swift
case transparent
```

### `named`

``` swift
case named(: Name)
```

### `rgb`

``` swift
case rgb(red: UInt8, green: UInt8, blue: UInt8)
```

### `rgba`

``` swift
case rgba(red: UInt8, green: UInt8, blue: UInt8, alpha: UInt8)
```

### `hsv`

``` swift
case hsv(hue: Double, saturation: Double, value: Double)
```

### `custom`

``` swift
case custom(: String)
```

## Methods

### `representation(in:)`

``` swift
func representation(in graph: Graph) -> String?
```
