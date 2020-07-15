# Attribute

``` swift
@propertyWrapper public struct Attribute<Value>
```

## Inheritance

[`DOTRepresentable`](/DOTRepresentable), [`Attributable`](/Attributable)

## Initializers

### `init(_:)`

``` swift
public init(_ name: String)
```

## Properties

### `name`

``` swift
let name: String
```

### `wrappedValue`

``` swift
var wrappedValue: Value?
```

### `typeErasedWrappedValue`

``` swift
var typeErasedWrappedValue: Any?
```
