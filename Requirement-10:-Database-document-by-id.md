Returns the [Document] with the given [id], if it exists.

Example:

Assume you have a Collection instance named 'myCollection'

```
// Retrieve a document with a specific ID
final String documentId = 'example_document_id';
final Document? document = await collection.document(documentId);

// Check if the document exists
if (document != null) {
  // Document found, process it
  print('Document found:');
  print('ID: ${document.id}');
} else {
  // Document not found
  print('Document with ID $documentId not found.');
}
```