# APIRouteCollection

``` swift
protocol APIRouteCollection 
```

## Default Implementations

### `categoryIDParam`

``` swift
var categoryIDParam: PathComponent 
```

### `twarrtIDParam`

``` swift
var twarrtIDParam: PathComponent 
```

### `forumIDParam`

``` swift
var forumIDParam: PathComponent 
```

### `postIDParam`

``` swift
var postIDParam: PathComponent 
```

### `fezIDParam`

``` swift
var fezIDParam: PathComponent 
```

### `fezPostIDParam`

``` swift
var fezPostIDParam: PathComponent 
```

### `userIDParam`

``` swift
var userIDParam: PathComponent 
```

### `eventIDParam`

``` swift
var eventIDParam: PathComponent 
```

### `reportIDParam`

``` swift
var reportIDParam: PathComponent 
```

### `modStateParam`

``` swift
var modStateParam: PathComponent 
```

### `announcementIDParam`

``` swift
var announcementIDParam: PathComponent 
```

### `barrelIDParam`

``` swift
var barrelIDParam: PathComponent 
```

### `alertwordParam`

``` swift
var alertwordParam: PathComponent 
```

### `mutewordParam`

``` swift
var mutewordParam: PathComponent 
```

### `searchStringParam`

``` swift
var searchStringParam: PathComponent 
```

### `dailyThemeIDParam`

``` swift
var dailyThemeIDParam: PathComponent 
```

### `addOpenAuthGroup(to:)`

Adds Open Auth to a route. This route can be accessed without a token (while not logged in), but `req.auth.get(User.self)` will still
return a user if one is logged in.

``` swift
func addOpenAuthGroup(to: RoutesBuilder) -> RoutesBuilder 
```

### `addBasicAuthGroup(to:)`

For routes that require HTTP Basic Auth. Tokens won't work. Generally, this is only for the login route.

``` swift
func addBasicAuthGroup(to: RoutesBuilder) -> RoutesBuilder 
```

### `addTokenAuthGroup(to:)`

For routes that require a logged-in user. Applying this auth group to a route will make requests that don't have a valid token fail with a HTTP 401 error.

``` swift
func addTokenAuthGroup(to: RoutesBuilder) -> RoutesBuilder 
```

### `dateFromParameter(string:)`

Transforms a string that might represent a date (either a `Double` or an ISO 8601
representation) into a `Date`, if possible.

``` swift
static func dateFromParameter(string: String) -> Date? 
```

> 

#### Parameters

  - string: The string to be transformed.

#### Returns

A `Date` if the conversion was successful, otherwise `nil`.

### `getImagePath(for:format:usage:size:on:)`

Returns the file system path for the given image filename. Makes sure all image directories in the path exist.

``` swift
func getImagePath(for image: String, format: String? = nil, usage: ImageHandlerType, size: ImageSize, on req: Request) throws -> URL 
```

Currently, this fn returns paths in the form:
<WorkingDir>/images/\<full/thumb\>/<xx>/<filename>.jpg
where "xx" is the first 2 characters of the filename.

### `processImages(_:usage:on:)`

Takes an an array of `ImageUploadData` as input. Some of the input elements may be new image Data that needs procssing;
some of the input elements may refer to already-processed images in our image store. Once all the ImageUploadData elements are processed,
returns a `[String]` containing the filenames where al the images are stored. The use case here is for editing existing content with
image attachments in a way that prevents re-uploading of photos that are already on the server.

``` swift
func processImages(_ images: [ImageUploadData], usage: ImageHandlerType, on req: Request) -> EventLoopFuture<[String]> 
```

#### Parameters

  - images: The  images in `ImageUploadData` format.
  - usage: The type of model using the image content.
  - req: The incoming `Request`, on which this processing must run.

#### Returns

The generated names of the stored files.

### `processImage(data:usage:on:)`

Takes an optional image in Data form as input, produces full and thumbnail JPEG vrsions,
places both the thumbnail and full image in their respective directories, and returns the
generated name of the file on success, an empty string otherwise.

``` swift
func processImage(data: Data?, usage: ImageHandlerType, on req: Request) -> EventLoopFuture<String?> 
```

#### Parameters

  - data: The uploaded image in `Data` format.
  - usage: The type of model using the image content.
  - req: The incoming `Request`, on which this processing must run.

#### Returns

The generated name of the stored file, or nil.

### `archiveImage(_:on:)`

Archives an image that is no longer needed other than for accountability tracking, by
removing the full-sized image and moving the thumbnail into the `archive/` subdirectory
of the provided base image directory.

``` swift
func archiveImage(_ image: String, on req: Request) -> Void 
```

This is a synchronous operation, until such time as we can use SwiftNIO 2's asynchronous
file I/O.

#### Parameters

  - image: The filename of the image.
  - imageDir: The base image directory path for the image's context.

## Requirements

### categoryIDParam

``` swift
var categoryIDParam: PathComponent 
```

### twarrtIDParam

``` swift
var twarrtIDParam: PathComponent 
```

### forumIDParam

``` swift
var forumIDParam: PathComponent 
```

### postIDParam

``` swift
var postIDParam: PathComponent 
```

### fezIDParam

``` swift
var fezIDParam: PathComponent 
```

### fezPostIDParam

``` swift
var fezPostIDParam: PathComponent 
```

### userIDParam

``` swift
var userIDParam: PathComponent 
```

### eventIDParam

``` swift
var eventIDParam: PathComponent 
```

### reportIDParam

``` swift
var reportIDParam: PathComponent 
```

### modStateParam

``` swift
var modStateParam: PathComponent 
```

### announcementIDParam

``` swift
var announcementIDParam: PathComponent 
```

### barrelIDParam

``` swift
var barrelIDParam: PathComponent 
```

### alertwordParam

``` swift
var alertwordParam: PathComponent 
```

### mutewordParam

``` swift
var mutewordParam: PathComponent 
```

### searchStringParam

``` swift
var searchStringParam: PathComponent 
```

### registerRoutes(\_:​)

``` swift
func registerRoutes(_ app: Application) throws
```
