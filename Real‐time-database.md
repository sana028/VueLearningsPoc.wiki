### Real Time database

getDatabase :
Returns the instance of the Realtime Database SDK that is associated with the provided @firebase/app#FirebaseApp. Initializes a new instance with with default settings if no instance exists or if the existing instance uses a custom database URL.

How data is structured: it's a JSON tree
All Firebase Realtime Database data is stored as JSON objects. You can think of the database as a cloud-hosted JSON tree. Unlike a SQL database, there are no tables or records. When you add data to the JSON tree, it becomes a node in the existing JSON structure with an associated key. You can provide your own keys, such as user IDs or semantic names, or they can be provided for you using [push()](https://firebase.google.com/docs/reference/js/database#push).