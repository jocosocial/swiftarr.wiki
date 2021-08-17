# SiteLoginController

``` swift
struct SiteLoginController: SiteControllerUtils 
```

## Inheritance

[`SiteControllerUtils`](/swiftdocs/SiteControllerUtils)

## Methods

### `registerRoutes(_:)`

``` swift
func registerRoutes(_ app: Application) throws 
```

### `loginPageHandler(_:)`

``` swift
func loginPageHandler(_ req: Request) -> EventLoopFuture<View> 
```

### `loginPageLoginHandler(_:)`

``` swift
func loginPageLoginHandler(_ req: Request) -> EventLoopFuture<View> 
```

### `loginPageLogoutHandler(_:)`

``` swift
func loginPageLogoutHandler(_ req: Request) -> EventLoopFuture<View> 
```

### `createAccountPageHandler(_:)`

``` swift
func createAccountPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `createAccountPagePostHandler(_:)`

``` swift
func createAccountPagePostHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `resetPasswordPageHandler(_:)`

``` swift
func resetPasswordPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `resetPasswordPostHandler(_:)`

``` swift
func resetPasswordPostHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `recoverPasswordPostHandler(_:)`

``` swift
func recoverPasswordPostHandler(_ req: Request) -> EventLoopFuture<View> 
```

### `codeOfConductPageHandler(_:)`

``` swift
func codeOfConductPageHandler(_ req: Request) throws -> EventLoopFuture<View> 
```

### `loginUser(with:on:)`

``` swift
func loginUser(with tokenResponse: TokenStringData, on req: Request) -> EventLoopFuture<Void> 
```
