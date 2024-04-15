Developers using Couchbase Lite for Dart can provide SQL++ query strings using the SQL++ Query API. This API uses query statements of the form shown in Example ). The structure and semantics of the query format are based on that of Couchbase Server's SQL++ query language — see [SQL++ Reference Guide](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/index.html) and [SQL++ Data Model](https://docs.couchbase.com/server/current/learn/data/n1ql-versus-sql.html).

Use [Query.fromN1ql] to define a query through a SQL++ string. Then run the query using the [Query.execute()] method.

Example: 

```
final database = await Database.openAsync('hotels');
final query = await AsyncQuery.fromN1ql(
  database,
  'SELECT META().id AS docId FROM _ WHERE type = "hotel"',
);
final resultSet = await query.execute();
```