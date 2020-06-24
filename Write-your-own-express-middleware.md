## Write your own express middleware

When you start writing node/express you probably won't understand middleware (I didn't when I started). But when you do, it's awesome. An easy example of middleware is to set some local variables for the renderer.

```js
const setUserVariables = (req, res, next) => {
  if (!req.user) return next()

  res.locals.user = req.user
  res.locals.isNew = req.user.age == undefined

  next()
}
```

This middleware is called on all the routes except the login and register. This way your code stays clean and easy to read.