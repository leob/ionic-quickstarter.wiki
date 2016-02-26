To configure a backend provider e.g. Firebase, edit the appropriate values in the ```config-base.json``` file (under ```src/js/config```). The ```config-base.json``` file looks like this:

```
{
  "name": "app.config",
  "constants": {
    "APP": {
      "routerDefaultState": "app.auth.main.dash"
    },
    "FirebaseConfiguration": {
      "url": "https://your-firebase-app.firebaseio.com",
      "debug": false
    },
    "TwitterReauthentication": {
      "useReauthenticationHack": "false",
      "consumerKey": "TWITTER_CONSUMER_KEY",
      "consumerSecretKey": "TWITTER_CONSUMER_SECRET"
    }
  }
}
```

Here you can configure stuff like:

* the 'default' start page (```routerDefaultState```): this value will be picked up by the ```getStartPage``` method inside ```application.service.js```
* FirebaseConfiguration
* TwitterReauthentication (see below)

***NOTE:*** do **NOT** change the value of the "name" property ("name": "app.config"), this value is used by the build process (gulp) and should be left unmodified.

The values in the 'FirebaseConfiguration' section are simply placeholders (```"FirebaseConfiguration": {"url": "https://your-firebase-app.firebaseio.com"```}).

To set up Firebase: replace ```"https://your-firebase-app.firebaseio.com"``` with your real Firebase URL.

Firebase also has a "debug" option. Be aware that setting this ```debug``` option to ```true``` will generate A LOT of logging. You should only switch it on to debug/troubleshoot Firebase issues which you can't solve otherwise.  

To make your app use the Firebase implementation of the service (UserService), follow the guidelines from: https://github.com/leob/ionic-quickstarter/wiki/Dev-mode-and-production-mode-configuration

For an explanation of the 'TwitterReauthentication' config section, see:

https://github.com/leob/ionic-quickstarter/wiki/Setting-up-Twitter-authentication-with-Firebase
