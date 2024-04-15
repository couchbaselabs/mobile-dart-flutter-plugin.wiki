This method deletes a database with the given name from the specified directory.

```
  final String databaseName = 'my_database';
  final String? databaseDirectory = '/path/to/database/directory';

  try {
    // Remove the database
    await Database.remove(databaseName, directory: databaseDirectory);
    print('Database $databaseName removed successfully.');
  } catch (e) {
    print('Error occurred while removing the database: $e');
  }
```