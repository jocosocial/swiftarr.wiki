# Xoshiro

Random number generator that can be initialized with a seed value.
Copied from https:​//github.com/mattgallagher/CwlUtils/blob/master/Sources/CwlUtils/CwlRandom.swift

``` swift
public struct Xoshiro: RandomNumberGenerator 
```

## Inheritance

`RandomNumberGenerator`

## Nested Type Aliases

### `StateType`

``` swift
public typealias StateType = (UInt64, UInt64, UInt64, UInt64)
```

## Initializers

### `init(seed:)`

``` swift
public init(seed: StateType) 
```

### `init(seed:)`

``` swift
public init(seed: UUID) 
```

## Properties

### `state`

``` swift
private var state: StateType = (0, 0, 0, 0)
```

## Methods

### `next()`

``` swift
public mutating func next() -> UInt64 
```
