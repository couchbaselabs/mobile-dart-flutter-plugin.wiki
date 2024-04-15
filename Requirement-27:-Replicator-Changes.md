Returns a `Stream` to be notified of changes to the `status` of this replicator.

This is an alternative stream based API for the `addChangeListener` API.

Example:

```
    replicator.changes().listen((change) {
      print('Replicator is currently: ${change.status.activity.name}');
    });
```