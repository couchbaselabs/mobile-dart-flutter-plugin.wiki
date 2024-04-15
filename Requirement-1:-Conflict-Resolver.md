An object which is able to resolve a `Conflict` between the local and remote versions of a replicated `Document`.

Example: 

```
FutureOr<Document?> resolveConflict(Conflict conflict) {
  // Example conflict resolution logic
  if (conflict.localDocument != null && conflict.remoteDocument != null) {
    // Merge local and remote changes
    // For demonstration purposes, we'll just keep the remote changes
    return conflict.remoteDocument;
  } else if (conflict.localDocument != null) {
    // No remote changes, keep local changes
    return conflict.localDocument;
  } else {
    // Document deleted locally, let's delete it remotely too
    return null;
  }
}
```

```
// Create a ConflictResolver instance using the function
final resolver = ConflictResolver.from(resolveConflict);
```

```
// Now you can use this resolver with your replicator
config.addCollection(chatMessages, CollectionConfiguration(conflictResolver: resolver));
```
