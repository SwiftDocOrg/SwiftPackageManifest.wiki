# Product

Defines the executables and libraries produced by a package,
and makes them visible to other packages.

``` swift
public struct Product: Equatable
```

## Inheritance

`Decodable`, `Equatable`

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `` `type` ``

The type of product (`library` or `executable`).

``` swift
let `type`: `Type`
```

### `name`

The name of the product.

``` swift
let name: String
```

### `targets`

The targets that comprise the product.

``` swift
let targets: [String]
```
