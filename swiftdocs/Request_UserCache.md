# Request.UserCache

``` swift
public struct UserCache 
```

## Properties

### `request`

``` swift
let request: Request
```

## Methods

### `getHeader(_:)`

``` swift
func getHeader(_ userID: UUID) throws -> UserHeader 
```

### `getHeader(_:)`

``` swift
func getHeader(_ username: String) -> UserHeader? 
```

### `getHeaders(fromDate:forUser:)`

``` swift
func getHeaders(fromDate: Date, forUser: User) throws -> [UserHeader] 
```

### `getHeaders(_:)`

``` swift
func getHeaders(_ userIDs: [UUID]) -> [UserHeader] 
```

### `getBlocks(_:)`

``` swift
func getBlocks(_ user: User) throws -> Set<UUID> 
```

### `getBlocks(_:)`

``` swift
func getBlocks(_ userUUID: UUID) -> Set<UUID> 
```

### `getUser(_:)`

``` swift
func getUser(_ user: User) throws -> UserCacheData 
```

### `getUser(_:)`

``` swift
public func getUser(_ userUUID: UUID) -> UserCacheData? 
```

### `updateUser(_:)`

``` swift
@discardableResult
		public func updateUser(_ userUUID: UUID) -> EventLoopFuture<UserCacheData> 
```

### `updateUsers(_:)`

``` swift
public func updateUsers(_ uuids: [UUID]) -> EventLoopFuture<Void> 
```
