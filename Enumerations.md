Most of these are used in Model object fields, and are also used in API-level data transfer objects. Future work should probably decouple these.

The reason is: It's difficult enough to reason about how to modify an Enum that's directly tied to database values. When that same enum is *also* directly tied to API structures it becomes incredibly difficult to modify successfully. 

[[BarrelType]]

[[EventType]]

[[FezType]]

[[LikeType]]

[[ReportType]]

[[UserAccessLevel]]