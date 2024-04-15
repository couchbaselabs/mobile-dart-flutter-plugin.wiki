The QueryBuilder class serves as an entry point for building queries using the query builder API. It provides static methods to create instances of AsyncQueryBuilder and SyncQueryBuilder, which are used to build asynchronous and synchronous queries, respectively.

The QueryBuilder class also provides methods to start a new query and define selected columns, including select, selectAll, selectDistinct, and selectAllDistinct.

Example:

```
Stream<List<ChatMessage>> allChatMessagesStream() {
  // Construct the query to select document ID and name from the collection
  final query = const QueryBuilder()
      .select(
        SelectResult.expression(Meta.id), // Select document ID
        SelectResult.property('name'),    // Select 'name' property
      )
      .from(DataSource.collection(collection)); // Specify the collection

  // Subscribe to changes on the query and transform them into a stream of lists of ChatMessage objects
  return query.changes().asyncMap(
    (change) => change.results
        .asStream()
        .map((result) => CblChatMessage(result)) // Convert each result to a ChatMessage
        .toList(), // Collect the ChatMessages into a list
  );
}
```