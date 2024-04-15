Creates a configuration for a [Replicator].

Database and Channels are now moved under `CollectionConfiguration`

Example: 

```
final targetURL = Uri.parse('ws://18.220.129.162:4984/test');
final targetEndpoint = UrlEndpoint(targetURL);
final config = ReplicatorConfiguration(target: targetEndpoint);
config.addCollection(chatMessages, CollectionConfiguration(channels: ['100k:0']));
```