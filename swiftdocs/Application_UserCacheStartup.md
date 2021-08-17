# Application.UserCacheStartup

After boot but before handling requests, this code runs to fill the cache with data on all known
`User`s. LifecycleHandler is another part of Vapor's Services API.

``` swift
struct UserCacheStartup: LifecycleHandler 
```

## Inheritance

`LifecycleHandler`

## Methods

### `didBoot(_:)`

``` swift
func didBoot(_ app: Application) throws 
```
