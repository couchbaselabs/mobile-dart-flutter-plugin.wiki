Removes a previously added change listener.

Pass in the `token` that was handed out when adding the listener.

Regardless of whether a Future is returned or not, the listener immediately stops being called.

Example: 
```
    final token = await replicator.addChangeListener((change) {
      if (change.status.activity == ReplicatorActivityLevel.stopped) {
        print('Replication stopped');
      } else {
        print('Replicator is currently: ${change.status.activity.name}');
      }
    });

    await replicator.start();
```

You can remove listener by passing the token 
```
    replicator.removeChangeListener(token);
```
