Within this wiki it will explain the process that the application will go through on the setup stage of the project.

## Installing Packages and dependencies 
First the project will require a framework packages to get started with the project set-up. For the framework the project will use `Express.js` which will manage and organise the project and 'nodemon' for server side use. To install these dependencies enter the following commands within the command line:

Express.js - `npm install ejs -S`

Nodemon - `npm install -g nodemon` //installs this globally( -g )

Next, creation of a main file called: `main.js` will be the base of the application and will contain all the starting needs.  first the following command needs to be ran to initialise the current packages of the application:

`npm init`

After the packages file needs editing so that the file is able to be ran with the command: `npm start`. To do this, add this instead of the test script:

>scripts:
>
> "Start",  "nodemon main.js"
>

