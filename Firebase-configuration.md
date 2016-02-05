To configure a backend provider e.g. Parse.com or Firebase, edit the appropriate values in the ```config-base.json``` file (under ```src/js/config```). The ```config-base.json``` file looks like this:

```
{
  "name": "app.config",
  "constants": {
    "APP": {
      "routerDefaultState": "app.auth.main.dash"
    },
    "ParseConfiguration": {
      "applicationId": "applicationId",
      "javascriptKey": "javascriptKey"
    },
    "FirebaseConfiguration": {
      "url": "https://your-firebase-app.firebaseio.com",
      "debug": false
    },
    "ionicIO": {
      "appId": "appId",
      "apiKey": "apiKey"
    }
  }
}
```

Here you can configure stuff like:

* the 'default' start page (```routerDefaultState```): this value will be picked up by the ```getStartPage``` method inside ```application.service.js```
* ParseConfiguration and FirebaseConfiguration

***NOTE:*** do **NOT** change the value of the "name" property ("name": "app.config"), this value is used by the build process (gulp) and should be left unmodified.

The values in the 'ParseConfiguration' and 'FirebaseConfiguration' sections are simply placeholders (```"ParseConfiguration": {"applicationId": "applicationId","javascriptKey": "javascriptKey"}``` and ```"FirebaseConfiguration": {"url": "https://your-firebase-app.firebaseio.com"```}).

To set up Parse, replace the dummy values "applicationId" and "javascriptKey" with the real keys from your Parse setup, for instance:

```
    "ParseConfiguration": {
      "applicationId": "...your applicationId goes here...",
      "javascriptKey": "...your javascriptKey goes here..."
    }
```

Same story for Firebase: replace ```"https://your-firebase-app.firebaseio.com"``` with your real Firebase URL.

Firebase also has a "debug" option. Be aware that setting this ```debug``` option to ```true``` will generate A LOT of logging. You should only switch it on to debug/troubleshoot Firebase issues which you can't solve otherwise.  

To make your app use the Parse or Firebase implementation of the service (UserService), follow the guidelines from: https://github.com/leob/ionic-quickstarter/wiki/Dev-mode-and-production-mode-configuration
