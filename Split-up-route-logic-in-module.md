## Split up route logic in module
To keep the project clean and easy to maintain we will split up the route logic into modular files. The files will be named according the the base of the url. For example the `https://localhost:2000/users` route would be in the `routes/user.js` file. The content of that file would look as the following

```js
const express = require("express") 
const router = express.Router() // Or just require("express").Router()

// Middleware example on route
router.use((req, res, next) => {
  // Do something
  next()
})

// Routes (GET) : /user
router.get("/",, async (req, res) => {
  try {
   // ... Perform async operation to the database

    res.status(200).render("user.ejs", { ... })
  } catch (error) {
    console.log(error)
    res.status(500).send("Internal Server Error")
  }
})

module.exports = router
```
As you can see it's really easy and all you have to do to include this file in your app is to use it as middleware in your `app.js`

```js
app.use("/user", /* other middleware */, require("./routes/user"))
```

