It is used to register a listener to be notified of changes to the status of a replicator.

Example:

```
    replicator = await Replicator.createAsync(config);
    
    replicator.addChangeListener((change) {
      if (change.status.activity == ReplicatorActivityLevel.stopped) {
        print('Replication stopped');
      } else {
        print('Replicator is currently: ${change.status.activity.name}');
      }
    });

    await replicator.start();
```