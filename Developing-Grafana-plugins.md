We have developed two Grafana plugins. Our research about developing plugins for Grafana has been done using [Grafana's documentation](https://grafana.com/) and by looking at source code from Grafana and other plugins.

### Structure
The basic structure and style for developing Grafana plugins can be found [here](http://docs.grafana.org/plugins/developing/development/).

We have used npm and Grunt for automatic builds. The plugins are written in an ES6 standard in JavaScript and all code is transpiled into an ES5 standard with [babel](https://babeljs.io/) and bundled using [Browserify](http://browserify.org/) to work with Grafana. 

Our plugin code has the following structure:

´´´
<plugin folder>
  |--images
       |--<images>
  |--src
       |--module.js // For loading Grafana's SDK
       |--module.html // Main HTML for panel
       |--package.json // For using npm to install D3 in src so that it's copied to dist for use in Grafana.
       |--<Angular controller class inheriting from Grafana's SDK>
       |--<Other classes>
  |--test
       |--<tests for classes> // Note that we cannot test classes inheriting from Grafana's SDK
  |--Gruntfile.js
  |--karma.conf.js // For testing
  |--package.json // For npm
  |--plugin.json // For grafana
  |--README.md
´´´