Model objects are classes that work with Fluent's ORM model. See the [Vapor Docs](https://docs.vapor.codes/4.0/) for more.

Models should not conform to Content, and should not be directly returned from API calls. Each Model object has one or more Data Transfer Objects for this purpose.

Each model also has a Create<Model>Schema object, conforming to Migration, used to initially set up the database for this Model type. Since this server is only deployed for a limited time, 'update' migrations will hopefully not be needed.

[[Announcement]]

[[Barrel]]

[[Category]]

[[DailyTheme]]

[[Event]]

[[FezPost]]

[[Forum]]

[[ForumEdit]]

[[ForumPost]]

[[ForumPostEdit]]

[[FriendlyFez]]

[[FriendlyFezEdit]]

[[ModeratorAction]]

[[ProfileEdit]]

[[RegistrationCode]]

[[Report]]

[[Token]]

[[TwarrtEdit]]

[[User]]

[[UserNote]]

## Pivots

Pivots are Models that exist to support Sibling (many-to-many) relations.

[[FezParticipant]]

[[ForumReaders]]

[[PostLikes]]

[[TwarrtLikes]]
