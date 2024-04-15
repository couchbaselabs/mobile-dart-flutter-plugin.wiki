Creating indexes can speed up the performance of queries. A query will typically return results more quickly if it can take advantage of an existing database index to search, narrowing down the set of documents to be examined.

## Creating a new index
You can use SQL++ or QueryBuilder syntaxes to create an index.

Example 2. creates a new index for the type and name properties, shown in this data model:

Example 1. Data Model
```
{
  "_id": "house1",
  "type": "house",
  "name": "The Mansion",
  "overview": "Best view",
  "state": "Idaho"
}
```

## SQL++
The code to create the index will look something like this:

Example 2. Create index with SQL++
```
final config = ValueIndexConfiguration(['type', 'name']);
await database.createIndex('TypeNameIndex', config);
```

## QueryBuilder
The code to create the index will look something like this:

Example 3. Create index QueryBuilder
```
final typeExpression = Expression.property('type');
final nameExpression = Expression.property('name');
final valueIndexItems = {
    ValueIndexItem.expression(typeExpression),
    ValueIndexItem.expression(nameExpression),
};
final index = IndexBuilder.valueIndex(valueIndexItems);
await database.createIndex('TypeNameIndex', index);
```

## Summary
When planning the indexes you need for your database, remember that while indexes make queries faster, they may also:

- Make writes slightly slower, because each index must be updated whenever a document is updated.
- Make your Couchbase Lite database slightly larger.

So too many indexes may hurt performance. Optimal performance depends on designing and creating the right indexes to go along with your queries.