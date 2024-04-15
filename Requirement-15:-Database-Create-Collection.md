A collection can be thought of as a table in the relational database. Each
collection belongs to a `Scope`, which is simply a namespace, and has a name
that is unique within its `Scope`.

When a new `Database` is created, a default collection named `_default` will
be automatically created. The default collection is created under the
default scope named `_default`. The name of the default collection and scope
can be referenced using the `Collection.defaultName` and `Scope.defaultName`
constants.

**Note**: The default collection cannot be deleted.

When creating a new collection, the collection name and the scope name are
required. The naming rules for collections and scopes are as follows:

- Must be between 1 and 251 characters in length.
- Can only contain the characters A-Z, a-z, 0-9, and the symbols _, -, and
  %.
- Cannot start with _ or %.
- Both scope and collection names are case-sensitive.

Example

```
// Create or get a collection named "users" in the default scope
final Collection usersCollection = await database.createCollection('users');

// Alternatively, create or get a collection named "posts" in a specific scope
final Collection postsCollection = await database.createCollection('posts', 'myScope');
```