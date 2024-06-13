To fetch the documents data in cloud firestore we will use two methods
1.getDoc
2.getDocs

### getDoc 

 getDoc is used to fetch the one document from collection, we send document name as param to the getDoc and it will return that document.
  
### Syntax: 
```
await getDoc(doc(db,'collection-name','document-name'))
```

### getDocs :
 getDocs is used to fetch the all documents from the collection.

### Syntax:
```
await getDocs(collection(db,'collection-name'))
```