It creates a replicator for replicating documents between a local `SyncDatabase` and a target database.

Example:
```
    final targetURL = Uri.parse('ws://18.220.129.162:4984/test');
    final targetEndpoint = UrlEndpoint(targetURL);
    final config = ReplicatorConfiguration(target: targetEndpoint);
    replicator = await Replicator.createSync(config);
```

Now you can start the replicator or perform other operations with it.