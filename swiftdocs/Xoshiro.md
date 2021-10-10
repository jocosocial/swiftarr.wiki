# Xoshiro

Random number generator that can be initialized with a seed value.
Copied from https:​//github.com/mattgallagher/CwlUtils/blob/master/Sources/CwlUtils/CwlRandom.swift

``` swift
public struct Xoshiro: RandomNumberGenerator 
```

The idea here is that this RNG is seeded with a user's userID, and will always produce the same sequence of numbers when building a user's identicon..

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
