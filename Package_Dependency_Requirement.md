# Package.Dependency.Requirement

``` swift
public enum Requirement
```

## Inheritance

`Decodable`, `Equatable`

## Nested Type Aliases

### `Range`

``` swift
public typealias Range = (lowerBound: String, upperBound: String)
```

## Enumeration Cases

### `revision`

A specific revision.

``` swift
case revision(: [String])
```

### `range`

A range of version numbers.

``` swift
case range(: [Range])
```

### `branch`

A branch.

``` swift
case branch(: [String])
```

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Methods

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: Package.Dependency.Requirement, rhs: Package.Dependency.Requirement) -> Bool
```
