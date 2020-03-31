# Color.Name.GradientStyle

``` swift
public enum GradientStyle
```

## Inheritance

`Hashable`, `String`

## Enumeration Cases

## rgb

``` swift
case rgb(red: UInt8, green: UInt8, blue: UInt8)
```

## radial

``` swift
case radial
```

## linear

``` swift
case linear
```

## transparent

``` swift
case transparent
```

## named

``` swift
case named(: Name)
```

## hsv

``` swift
case hsv(hue: Double, saturation: Double, value: Double)
```

## custom

``` swift
case custom(: String)
```

## rgba

``` swift
case rgba(red: UInt8, green: UInt8, blue: UInt8, alpha: UInt8)
```

## Initializers

## init(stringLiteral:)

``` swift
public init(stringLiteral value: String)
```
