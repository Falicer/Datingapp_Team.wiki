## Try to implement some sort of relational database in mongdbo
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

<details>
<summary>Database relation | Image</summary>
<img src="https://i.gyazo.com/c890a50448d4baeb01990c080b7809f7.png" alt="Image DB relationships">
</details>


## Use mongoose to object model your database
Although MongoDB isn't really meant to be relational, you can sort of achieve it. With Mongoose you can easily nest schemas and create sub-documents. You sometimes want to have sub-documents because they make more sense that way. For the dating app I nest a "match" schema inside the user schema. I did this because the user is the only one that needs access to it. This could have been achieved by creating a seperate document and referring the id inside the user. The way I did it is that I have a "match" schema that is nested in both users when they have a match. When creating the match I store the same `_id` in both user matches.

```js
const { model, Schema, Types } = require("mongoose")

const MatchSchema = new Schema({
  user: {
    _id: Types.ObjectId,
    name: String,
    image_src: String,
  },
  chatId: {
    type: Types.ObjectId,
    ref: "chat",
  },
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
  likesReceived: [{ type: Types.ObjectId, ref: "user" }], // Collect likes received (store other user ids)
  matches: [MatchSchema],
})

const Model = model("user", UserSchema)

module.exports = Model

```

### Sources
- https://docs.mongodb.com/manual/tutorial/model-embedded-one-to-one-relationships-between-documents/