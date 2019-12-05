Within this wiki it will explain the process that the application will go through on the setup stage of the project.

## Installing Packages and dependencies 
First the project will require a framework packages to get started with the project set-up. For the framework the project will use `Express.js` which will manage and organise the project and 'nodemon' for server side use. To install these dependencies enter the following commands within the command line:

Express.js - `npm install ejs -S`

Nodemon - `npm install -g nodemon` - installs this globally( -g )

Next, creation of a main file called: `main.js` will be the base of the application and will contain all the starting needs.  first the following command needs to be ran to initialise the current packages of the application:

`npm init`

After the packages file needs editing so that the file is able to be ran with the command: `npm start`. To do this, add this instead of the test script:

```
scripts:
 "Start",  "nodemon main.js"
```
## Defining port and server set-up

After this, enter the following code within was placed within the main.js file for defining the port and server setup:
```
"use strict";

const express = require('express');
 
const app = express();

const port = 3000;

app.set('view engine', 'ejs');


app.get("/", (req, res) =>{
    res.send("<h1>Welcome to the AAF Express JS server</h1>");
});


app.listen(port, ()=>{
   console.log(`The AAF express js server has started and is listerning on port number:${port}`);
});
```
Now that the server is all setup, the running command to test manual test this would be:

`http://localhost:3000` - or port that was defined (e.g. http://localhost:portNumber)

Lastly, the express-layout package needs to be installed for layout support throughout the application. to install and set-up please use the following commands and code(the code should be placed within the main.js file):

`npm install express-layout` - this will install the required packages.

`npm install express-ejs-layouts` - this will install all dependencies needed for ejs-layouts

Required code:

```
var express = require('express'),
    layout = require('express-layout'),
    app = express();
 
app.use(layout());
```
