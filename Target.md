# Target

The basic building blocks of a package.

``` swift
public struct Target: Equatable
```

A target can define a module or a test suite.

Targets can depend on other targets in this package,
and on products in packages which this package depends on.

## Inheritance

`Decodable`, `Equatable`

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `` `type` ``

The type of target (`regular`, `test`, or `system`)

``` swift
let `type`: `Type`
```

### `name`

The name of the target.

``` swift
let name: String
```

### `path`

The path to the target sources.

``` swift
let path: String?
```

### `excludedPaths`

The paths to sources that are excluded from the target.

``` swift
let excludedPaths: [String]
```

### `dependencies`

The names of the dependencies used by the target.

``` swift
let dependencies: [String]
```

### `resources`

The paths to resources bundled into the target.

``` swift
let resources: [String]
```

### `settings`

The settings specified for build the target.

``` swift
let settings: [String]
```

### `cModuleName`

The name used for C modules.

``` swift
let cModuleName: String?
```

### `providers`

The providers of system packages used by the target.

``` swift
let providers: [SystemPackageProvider]
```
