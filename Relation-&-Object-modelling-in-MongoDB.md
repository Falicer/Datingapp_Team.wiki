# Topic - Jesse

It's a weird thing to do, you have a database like MongoDB that is meant to be non-relational and NoSQL. You use MongoDB for keeping your database simple why add more complexity? Well to be honest you don't need to have everything being relational; just some parts. You can embed data in other data and create a one-to-one relationship between them. The reason for doing this is to keep the read operations to a minimum. You need to keep your data calls to a minimum and this is good approach. 

MongoDB gives a good example of how this is done, and it's actually really easy.
```js
// patron document
{
   _id: "joe",
   name: "Joe Bookreader"
}

// address document
{
   patron_id: "joe", // reference to patron document
   street: "123 Fake Street",
   city: "Faketon",
   state: "MA",
   zip: "12345"
}
```
In this example you have two documents, the patron and address document. The downfall of this approach is you need to first get the is of the patron document before you can look for the address document. You are going to need to perform two search operations. And if you frequently need to use the address data for your application, lets says 10000 times a day, you will end up with 20000 operations. You can decrease this amount by embedding the address document in the patron document like this:.
```js
{
   _id: "joe",
   name: "Joe Bookreader",
   address: {
     street: "123 Fake Street",
     city: "Faketon",
     state: "MA",
     zip: "12345"
  }
}
```

A way to use this approach in our dating app, we had three main pieces of data in mind. We need a user document, a match document and a chat document. We need a user document for storing all the personal data and closely related data like matches, likes, dislikes. We also need a match document, or in our case a subdocument inside the user document. And finally we will need a chat document for storing chat related data, mainly messages. You don't want to store this inside the user because you don't always need this data, only when your in a chat. Also the chat document can get a lot bigger than the other documents because of the messages.

**Why have match as a subdocument**<br>
The reason for having the match document as a nested document is because you don't need that much data inside the match document itself. Data that could be stored on a match document is: the other user account, and the chat id, and that's it. You don't need to keep it in a separate collection.

Jesse took a similar approach for previous assignment in which you would have a user collection and matches collection. In the user collection you have user documents that contain data about the person (name, age, etc..), and you have an array of match ids that you can use to search in the matches collection for certain matches. The matches collection contains of match documents that store the chat messages and both user ids.

**Old user document**<br>
![Screenshot mongo old data](https://github.com/Falicer/Datingapp_Team/blob/master/assets/images/Screenshot%202020-06-25%20at%2000.40.44.png)

This approach isn't too bad, but I think it would be more logical to have a chat collection instead of a matches collection. A chat document contains all the messages and the id of the match. I think it's better to keep your match object inside the user document in which you store the match id, other user id ,name and image  (for displaying them on the matches page) and the chat id. 

**Current user document**<br>
![Screenshot mongo new data user document](https://github.com/Falicer/Datingapp_Team/blob/master/assets/images/Screenshot%202020-06-25%20at%2001.04.59.png)

**Current chat document**<br>
![Screenshot mongo new data chat document](https://github.com/Falicer/Datingapp_Team/blob/master/assets/images/Screenshot%202020-06-25%20at%2001.05.26.png)

## Use mongoose to object model your database
Although MongoDB isn't really meant to be relational, you can sort of achieve it. With Mongoose you can easily nest schemas and create subdocuments. You sometimes want to have subdocuments because they make more sense that way. For the dating app I nest a `match` schema inside the `user` schema. I did this because the user is the only one that needs access to it. This could have been achieved by creating a seperate document and referring the id inside the user. The way I did it is that I have a `match` schema that is nested in both users when they have a match. When creating the match I store the same `_id` in both match subdocuments inside both users.

To generate an id you can create an empty schema and retrieve the id from it. When you don't save it, it won't be stored on the database.
```js
const { Schema, model } = require("mongoose")

const emptySchema = new Schema({})
const emptyModel = model("_", _schema)
const generateId = () => new _emptyModel()._id
```

With this function I can create different subdocument with same id, which makes searching/querying for them easier. 

```js
/* === User Model === */

const { model, Schema, Types } = require("mongoose")

const MatchSchema = new Schema({
  user: {
    _id: Types.ObjectId, // Define type as ObjectId (MongoDB "primary" key)
    name: String, // Use the name and image_src for the matches page, no need to have an extra search operation for the other user
    image_src: String, 
  },
  chatId: Types.ObjectId,
})

const UserSchema = new Schema({
  name: {
    type: String,
    required: true,
  },
  email: {
    type: String,
    require: true,
  },
  image_src: String,
  password: {
    type: String,
    require: true,
  },
  age: Number,
  gender: String,
  sexuality: String,
  likesReceived: [{ type: Types.ObjectId }], // Collect likes received (store other user ids)
  dislikesReceived: [{ type: Types.ObjectId }], // Collect likes received (store other user ids)
  matches: [MatchSchema], // Subdocument
})

const Model = model("user", UserSchema)

module.exports = Model

/* === Chat Model === */

const MessageSchema = new Schema({
  type: String,
  content: String, // Either a link to a gipihy or text message
  userId: Types.ObjectId,
  date: {
    type: Date,
    default: Date.now,
  },
})

const ChatSchema = new Schema(
  {
    matchId: {
      type: Types.ObjectId,
      required: true,
    },
    messages: [MessageSchema],
  },
  { timestamps: true }
)

const Model = model("chat", ChatSchema)

module.exports = Model

```

### Sources
- https://docs.mongodb.com/manual/tutorial/model-embedded-one-to-one-relationships-between-documents/
- https://zellwk.com/blog/mongoose-subdocuments/