### Format in index.js

* Require express, body-parser and other modules
* Call express() and assign to app
* Using app.use, connect the middlewares like body-parser, passport session etc
* For routes, create express router in routes and export them so that it can be imported in index.js
* Another way is exporting it as a callback with app as argument
* Listen app at a specific port

### Routes

* Require or Import the necessary modules
* Using express router or app obtained from callback, create get or post routes
* Export express router and in case of callback way use module.exports of the function

### Models

* Import mongoose
* Create Schema containing the properties and their types and default values and/or ref to other Schema
* Create model with 1st argument as name of the collection and 2nd argument of Schema object

### Middlewares

* 3 arguments with req, res and next