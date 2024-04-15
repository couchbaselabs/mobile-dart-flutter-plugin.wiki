Creates an authenticator for HTTP Basic (username/password) auth.

Example:

```
  final targetURL = Uri.parse('ws://18.220.129.162:4984/test');
  final targetEndpoint = UrlEndpoint(targetURL);
  final config = ReplicatorConfiguration(target: targetEndpoint);
  config.authenticator = BasicAuthenticator(username: "test", password: "password");
```