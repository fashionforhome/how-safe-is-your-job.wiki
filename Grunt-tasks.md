This page explains the grunt tasks configured for "How safe is your job?".

#### Single Grunt tasks

* babel - the frontend is written in ECMAScript 6, Babel compiles the .es6 files down to ES5 (.js files) to enable it to run in the browsers
* bower - installs the dependencies of the frontend e.g. jQuery and Handlebars
* browserify - bundles all the JS files into a single app.js
* uglify - minifies the app.js into app.min.js
* watch - runs Babel, Browserify and Uglify whenever a .es6 file changes

#### Custom Grunt tasks

* default - runs bower, babel, browserify and uglify
* build-js - runs babel, browserify and uglify