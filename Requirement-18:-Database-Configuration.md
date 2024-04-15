Configure database operations such as opening or copying, including options for specifying the directory and encryption key.

Example

```
final key = await EncryptionKey.passwordAsync('secret password');
final config = DatabaseConfiguration(encryptionKey: key);
final database = await Database.openAsync('my-database', config);
```