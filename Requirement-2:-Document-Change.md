```
void handleDocumentChange(DocumentChange change) {
  print('Change for document with ID: ${change.documentId}');
  if (change.deleted) {
    print('Document was deleted');
  } else {
    print('Document was modified');
    print('New document content: ${change.newDocument}');
  }
}
```

```
// Add a listener to listen for changes to a specific document
final String documentId = 'example_document_id';
final listenerToken = await myCollection.addDocumentChangeListener(documentId, handleDocumentChange);
```

```
// Later, you can remove the listener when it's no longer needed
myCollection.removeChangeListener(listenerToken);
```

```
// Now, whenever there are changes to the document with ID 'example_document_id',
// the handleDocumentChange function will be called with the respective change information.
```