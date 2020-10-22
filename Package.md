# Package

Information about a Swift package as provided by its manifest.

``` swift
public struct Package: Equatable
```

Use `JSONDecoder` to decode a `Package` value
from the output of running `swift package dump-package`
in a directory containing a valid `Package.swift` manifest.

> 

> 

## Inheritance

`Decodable`, `Equatable`

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `name`

The name of the package.

``` swift
let name: String
```

### `products`

The products provided by the package.

``` swift
let products: [Product]
```

### `dependencies`

The dependencies used by the package.

``` swift
let dependencies: [Dependency]
```

### `targets`

The targets defined in the package.

``` swift
let targets: [Target]
```

### `platforms`

The platforms supported by the package.

``` swift
let platforms: [SupportedPlatform]
```

### `cModuleName`

The name used for C modules.

``` swift
let cModuleName: String?
```

### `cLanguageStandard`

The C programming language standard used by the package.

``` swift
let cLanguageStandard: String?
```

### `cxxLanguageStandard`

The C++ programming language standard used by the package.

``` swift
let cxxLanguageStandard: String?
```

### `toolsVersion`

Declares the minimum version of Swift required to build this package.

``` swift
let toolsVersion: String
```
