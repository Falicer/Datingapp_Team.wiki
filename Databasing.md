To have a functional dating app we need to use a database for storing:
- The user accounts
- The matches, likes and dislikes for each user
- And all the messages in the chat

## What did we use for the database?
![MongoDB Logo](https://webassets.mongodb.com/_com_assets/cms/mongodb_logo1-76twgcu2dm.png)  
For working on the database we decided to use [MongoDB](https://www.mongodb.com/).
Some team members already had experience with MongoDB and learned about it during the lessons.

MongoDB is a NoSQL database, which means it doesn't really on the tables, primary keys and foreign keys. It's similar to JSON, but instead of objects you can them documents. The reason for using MongoDB is because it allows for a quick setup. You don't need to think about primary and foreign keys. Because we don't have that much data we need to store, MongoDB provides a great and free solution.

---

![Mongoose Logo](https://miro.medium.com/max/1214/1*rchG6FrxrvUsgxnfgoq8ow.png)
To make it more easy for us we are going to use [Mongoose](https://mongoosejs.com/). Mongoose is a wrapper for MongoDB, it makes creating queries easy and you don't need to write any boilerplate code.