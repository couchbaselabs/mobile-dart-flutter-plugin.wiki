Saves a `document` to this collection, resolving conflicts through `ConcurrencyControl`. 

When write operations are executed concurrently, the last writer will win by default. In this case the result is always `true`.

To fail on conflict instead, pass `ConcurrencyControl.failOnConflict` to `concurrencyControl`. In this case, if the document could not be saved the result is `false`. On success it is `true`.

Example: 

Assume you have a Collection instance named 'myCollection'

```
// Create a MutableDocument
final MutableDocument newDocument = MutableDocument({'key': 'value'});
```

```
// Save the document to the collection with default concurrency control (last write wins)
final bool success = await myCollection.saveDocument(newDocument);
print('Document saved successfully: $success');
```

```
// Simulate concurrent write operations
// Another process updates the document after you fetched it but before you save it
final MutableDocument updatedDocument = MutableDocument({'key': 'updated_value'});
// Saving the updated document with default concurrency control will override your changes
final bool successAfterConcurrentWrite = await myCollection.saveDocument(updatedDocument);
print('Document saved successfully after concurrent write: $successAfterConcurrentWrite');
```

```
// Now let's save the document again, but this time we want to fail on conflict
final bool successWithFailOnConflict = await myCollection.saveDocument(
  newDocument,
  ConcurrencyControl.failOnConflict,
);
print('Document saved successfully with fail on conflict: $successWithFailOnConflict');
```

If there's a conflict, this time the save operation will fail and return false. You can handle this case accordingly in your application.