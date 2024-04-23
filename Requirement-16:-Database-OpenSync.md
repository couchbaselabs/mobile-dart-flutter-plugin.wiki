This method opens a Couchbase Lite database asynchronously with the given name and configuration. It executes the current isolate. If the database does not yet exist, it will be created.

Note: This is needed to setup if we use the plugin in mobile side. The name of the database name is just a reference name that will save inside mobile app.

Example:

```
  final String databaseName = 'my_database';
  final DatabaseConfiguration configuration = DatabaseConfiguration();

  // Open the database synchronously
  final SyncDatabase database = Database.openSync(databaseName, configuration);

  print('Database $databaseName opened successfully.');

  // Now you can interact with the database using the 'database' instance
  // For example:
  // - Perform queries
  // - Insert/update/delete documents
  // - Create replicators

  // Remember to close the database when you're done
  database.close();
  print('Database $databaseName closed successfully.');
```