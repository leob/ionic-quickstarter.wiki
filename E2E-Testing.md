# End to End (E2E) Testing

> Note: This is currently a work in progress at github.com/tjaffri/ionic-quickstarter.

The project is set up for basic end to end (E2E) testing via protractor. You can read more about protractor at: http://angular.github.io/protractor/#/tutorial

## Machine Setup
Start by ensuring protractor is installed.
```
npm install -g protractor
```

> Note: You might see some python errors during this install. These are likely benign. [See here](https://github.com/angular/protractor/issues/1969).

Use the web manager to install the chrome-driver and selenium server.
```
web-driver update
```

> Note: This might fail for you with an error indicating web-driver was not found. If so, try running:
```
>    npm install -g webdriver-manager
>    web-driver-manager update
```

## Test structure

## Introduction to the default tests

## Writing new tests

## References
1. http://learn.ionicframework.com/formulas/Protractor/
2. http://angular.github.io/protractor/#/tutorial