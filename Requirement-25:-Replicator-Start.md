Starts this replicator with an option to `reset` the local checkpoint of the replicator.

When the local checkpoint is reset, the replicator will sync all changes since the beginning of time from the remote database.

The method returns immediately; the replicator runs asynchronously and will report its progress through the `changes` stream.

Example:

```
await replicator.start();
```

To enable the reset 

```
await replicator.start(reset: true);
```