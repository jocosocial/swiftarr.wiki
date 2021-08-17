# UserCacheData

``` swift
public struct UserCacheData 
```

## Initializers

### `init(userID:user:blocks:mutes:mutewords:alertwords:)`

``` swift
init(userID: UUID, user: User, blocks: [UUID]?, mutes: [UUID]?, mutewords: [String]?, alertwords: [String]?) 
```

## Properties

### `userID`

``` swift
let userID: UUID
```

### `username`

``` swift
let username: String
```

### `displayName`

``` swift
let displayName: String?
```

### `profileUpdateTime`

``` swift
let profileUpdateTime: Date
```

### `userImage`

``` swift
let userImage: String?
```

### `blocks`

``` swift
let blocks: Set<UUID>?
```

### `mutes`

``` swift
let mutes: Set<UUID>?
```

### `mutewords`

``` swift
let mutewords: [String]?
```

### `alertwords`

``` swift
let alertwords: [String]?
```

## Methods

### `getBlocks()`

``` swift
func getBlocks() -> Set<UUID> 
```

### `getMutes()`

``` swift
func getMutes() -> Set<UUID> 
```

### `makeHeader()`

``` swift
func makeHeader() -> UserHeader 
```
