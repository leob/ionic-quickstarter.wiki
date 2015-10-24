Some people using the quickstarter project have reported that, after setting up the project according to the guidelines in the README and running the app in a browser using ```ionic serve```, they get a blank page with the message:

```Error: ENOENT: no such file or directory ... index.html```

In this happens, I would advise you to run "ionic serve" with the arguments '-l' and '-c', so:

```ionic serve -l -c```

In some cases, the addition of "-l" in itself seems to be already enough to fix the problem (not sure about this, but the point seems to be that "-l" causes the default ```gulp``` process to run twice, which in some cases seems to do the trick).

However if the problem remains, then look at the messages in your console (terminal) window, which were enabled through the "-c" argument. Normally you should see an error message/stacktrace in the terminal/console which should tell you what is going wrong.

Very often, the error that people see will be the following:

```libsass bindings not found. Try reinstalling node-sass?```

This issue has been reported by many Ionic users, and there are multiple discussion threads about it on the Ionic Forum. Here are some useful discussion threads:

http://forum.ionicframework.com/t/error-running-gulp-sass/32311/9 http://forum.ionicframework.com/t/libsass-bindings-not-found/27881

You may want to try the "npm update" solution from the second post (I didn't try this, don't know how reliable it is), or you may want to downgrade nodejs to a lower version, as per the first post (this is the one I am more confident in).

**Quick tip:**

If you wish you can use a tool such as ```nvm``` (Nodejs Version Manager) to install and run multiple nodejs versions on your system, selecting the desired nodejs version for each task. So you can keep the newest cutting edge nodejs versions installed for whatever purpose, while for Ionic development you fall back to for instance v.0.12.x.
