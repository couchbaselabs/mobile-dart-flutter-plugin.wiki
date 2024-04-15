Returns this replicator's status.

Example:

```
     replicator = await Replicator.createAsync(config);
     final status = await replicator.status;
     print(status.activity.name);
```