[Live version](https://dating-app-team.herokuapp.com/login) of this application

**NOTE:**
Because Heroku resets it's dynos (files) every 24 hours. You won't be able to see the other user images (at least not the older users). This isn't a bug, this is just how Heroku works. To fix this I would have to store the images on a database

## Deploy your node app and .env variables
For deployment we used Heroku, because it's cheap and quite easy. Heroku is a free and fairly easy to use cloudplatform. You can link your Github to your app for continues deployment (we didn't do that). There are only a few things you need to keep in mind when deploying:
- Include your environment variables
- Turn your PORT into an environment variable
- Deploy from your master branch


The environment variables you have included are (and should be) pretty much always ignored by the gitignore. A few variables the app depends on are the API key for Giphy and the connection URL for MongoDB. You can define your environment variables in the settings of your app, there you can add/edit the **Config Vars**.

![Heroku screenshot config vars](https://github.com/Falicer/Datingapp_Team/blob/master/assets/images/heroku-variables.png)

There are a few things you need to make sure in your code. You need to have the package script: `npm start` that runs node on your "app" file; `node app.js` or `node index.js` (are most common).

```json
"scripts": {
    "start": "node app.js",
},
``` 
and you also need to set your server port to an environment variable named `PORT`. This is easy to forget, at least that's what I've experienced in the past.

```js
// If process.env.PORT is undefined, use localhost port 2000
const PORT = process.env.PORT || 2000
```

**Github**
You can set up your Heroku application to be connected to your Github repository. This is handy because it takes away the trouble of deploying by hand each time. When you connect your repo to your Heroku app, your app will automatically update when you push to your repository. This creates a continuous deployment flow for your application. And it's extremely easy (if you configured your app/code appropriately). 

![Heroku screenshot github connection](https://github.com/Falicer/Datingapp_Team/blob/master/assets/images/heroku-github-connection.png)

But if you don't own the repository and still want to deploy (in my case), you can also use the command line to deploy your application. To this you need to have the Heroku-cli installed.

**Homebrew** [link](https://brew.sh/)
```
⚡️ brew tap heroku/brew && brew install heroku
```
else
```
⚡️ curl https://cli-assets.heroku.com/install.sh | sh
```

When you have the Heroku-cli installed you can run
```
heroku login
```
This will open a new window on the verification page (oAuth). When you've done this you need to checkout your `master` branch, add & commit your changes.
```
⚡️ git add .
⚡️ git commit -m "Ready to deploy"
⚡️ git push heroku master
``` 


