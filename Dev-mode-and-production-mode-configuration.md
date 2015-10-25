In production mode (if you run on a device with ionic build or ionic run) then by default Parse.com will be used for login/authentication.

This is because in "production mode" the settings in the ```config-prod.json``` file are used, which set ```devMode = false``` and ```testMode = false```.

These flags, in turn, cause the user service to point to the Parse.com implementation (see https://github.com/leob/ionic-quickstarter/blob/master/src/js/app/user/services/user.service.js to understand how this works).

If you want to run in production mode but do NOT want to use Parse.com but another implementation (for instance the 'mock' implementation or the Firebase implementation), then you can do this in two ways:

* modify the values in ```config-prod.json```: if you set ```devMode = true``` then the "mock" user service implementation will be used

* modify the code of https://github.com/leob/ionic-quickstarter/blob/master/src/js/app/user/services/user.service.js to make it use the implementation that you want (for instance the Firebase or the 'mock' implementation)
