You can provide runtime parameters to your SQL++ query to make it more flexible. To specify substitutable parameters within your query string prefix the name with `$`

```
final db = await Database.openAsync('hotel');
final query = await Query.fromN1ql(
  db,
  r'''
  SELECT META().id AS docId
  FROM _
  WHERE type = $type
  ''',
);
query.parameters = Parameters({'type': 'hotel'});
```

1. Define a parameter placeholder `$type`.
2. Set the value of the `type` parameter.