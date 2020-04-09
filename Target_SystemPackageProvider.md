# Target.SystemPackageProvider

``` swift
public enum SystemPackageProvider
```

## Inheritance

`Equatable`

## Enumeration Cases

### `apt`

A list of packages installed using
the apt-get package manager on Ubuntu
to create a system package provider instance.

``` swift
case apt(: [String])
```

### `brew`

A list of packages installed using
the homebrew package manager on macOS
to create a system package provider instance.

``` swift
case brew(: [String])
```
