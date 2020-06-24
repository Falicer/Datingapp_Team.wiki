## Deploy your node app and .env variables
For deployment we used Heroku, because it's cheap and quite easy. Heroku is a free and fairly easy to use cloudplatform. You can link your Github to your app for continues deployment (we didn't do that). There are only a few things you need to keep in mind when deploying:
- Include your environment variables
- Turn your PORT into an environment variable
- Deploy from your master branch


The environment variables you have included are pretty much always ignored by the gitignore. A few variables the app depends on are the API key for Giphy and the connection URL for MongoDB. And something a lot of people will forget and don't know when they start with Heroku is this line:

```js
const PORT = process.env.PORT || 2000
```
This is essential and easy to forget.