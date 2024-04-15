Performs database maintenance. There's a 3 kinds of maintenance type

1. MaintenanceType.compact - Compact the database file and delete unused attachments.
2. MaintenanceType.reindex - Rebuild the database's indexes.
3. MaintenanceType.integrityCheck - Check for database corruption.

Example: 

Assume you have a Database instance named 'myDatabase'

```
// Perform database maintenance
try {
  await myDatabase.performMaintenance(MaintenanceType.compact);
  print('Database maintenance performed successfully.');
} catch (e) {
  print('Failed to perform database maintenance: $e');
}
```