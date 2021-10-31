# RegistrationCodeStatsData

Returns general info about registration codes.

``` swift
public struct RegistrationCodeStatsData: Content 
```

Each passenger gets sent an email with a unique registration code; the reg code allows them to create verified accounts.
This struct lets the admins quickly view some basic stats on account usage.

## Inheritance

`Content`

## Properties

### `allocatedCodes`

How many reg codes are in the database.

``` swift
var allocatedCodes: Int
```

### `usedCodes`

How many codes have been used to create verified accounts.

``` swift
var usedCodes: Int
```

### `unusedCodes`

How many codes have not yet been used.

``` swift
var unusedCodes: Int
```

### `adminCodes`

This exists so that if admins create new reg codes for people who lost theirs, we can track it.
There isn't yet any API for admins to do this; the number will be 0.

``` swift
var adminCodes: Int
```
