## Try to implement some sort of relation database in mongdbo
_Done by Jesse Dijkman_  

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