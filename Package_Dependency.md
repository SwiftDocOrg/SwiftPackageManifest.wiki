# Package.Dependency

Declares other packages that this package depends on.

``` swift
public struct Dependency: Equatable
```

## Inheritance

`Equatable`

## Properties

### `name`

The name of the dependency.

``` swift
let name: String?
```

### `url`

The URL for the dependency repository.

``` swift
let url: String
```

### `requirement`

The version requirements for the dependency.

``` swift
let requirement: Requirement
```
