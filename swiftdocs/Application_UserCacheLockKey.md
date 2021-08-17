# Application.UserCacheLockKey

A simple mutex lock provided by Vapor's Services API.. All code blocks that are protected
with this lock's `withLock()` method are serialized against each other.

``` swift
struct UserCacheLockKey: LockKey 
```

## Inheritance

`LockKey`
