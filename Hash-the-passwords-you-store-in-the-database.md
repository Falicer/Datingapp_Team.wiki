## Hash the passwords you store in the database

When you allow for the creation of user accounts, you are obligated to hash the user passwords. In node you can do this with a simple package called `bcrypt`. To use bcrypt is easy

```js
const { hash } = require("bcrypt")

...

const hashedPassword = await hash(password, 10)
```

**The 10 after the password is the salt, which defines how much you want to hash the passwords. The longer the more secure, but the longer it takes**