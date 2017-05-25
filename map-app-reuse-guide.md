# Re-using the map-app
## Design notes - planning for re-use
### Requirements

The map-app must run in three environments:
* Locally from the `www` directory, with debugging enabled
* Locally in a `www-built` directory, using the optimized javascript, debugging disabled
* From the website to which it is deployed.

We do not want to change the URL for the existing map-app (which shows the coops-uk data), because it has been widely published. If we do change it, then we need to add a redirection.
### Files and directories

The following files should be specific to each application that re-uses the map-app:
* `Makefile`
* HTML file for the page in which the map-app sits
* `app.js` requireJS configuration
* `main.js` javascript to launch the map-app
* `build.js` used by the [requirejs optimizer](http://requirejs.org/docs/optimization.html)

It would be desirable to strip out from `app.js` those parts that apply to any re-use of the map-app.

It may be that `build.js` can be generic, with application-specific parameters passed in on the command line.
For example:
```
node r.js -o build.js dir=my-app-built-dir
```





