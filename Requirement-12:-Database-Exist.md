This method checks whether a database with the given name exists in the specified directory or not.

Example

```
final String databaseName = 'my_database';
final String? databaseDirectory = '/path/to/database/directory';

try {
  // Check if the database exists
  final bool databaseExists = await Database.exists(databaseName, directory: databaseDirectory);

  if (databaseExists) {
    print('Database $databaseName exists in the directory $databaseDirectory.');
  } else {
    print('Database $databaseName does not exist in the directory $databaseDirectory.');
  }
} catch (e) {
  print('Error occurred while checking database existence: $e');
}
```
