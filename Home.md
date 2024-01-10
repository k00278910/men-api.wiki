**Project Steps (REST API using Mongo-Express-Nodejs)**
* npm init -y (set up project, create package.json)

* touch .gitignore

**Set Up Express & Nodemon dev dependency**

* npm install -D express nodemon

* touch app.js (creates file)

-Add package.json (in scripts)

 "start": "nodemon app.js"

-In app.js ()
Set express server routes - listen port 3000

* npm run start (run and then view in localhost:3000)

** Add Middlewares **
(different applications use to communicate with each other)

**Express Structure**

routes-index.js will manage all your public type pages

api-index.js will manage all your API's

** Create database on MongoDB Atlas ** 

** Create connection and handlers config/db.js ** 

** Install mongoose dependency for Express Mongo Interaction **

** Create .env file to hold connection credentials **

** Create user model with schema & add user model access to controller **

-This **RESTful API** does not contain a 'VIEW' frontend so 'POSTMAN' (OR 'INSOMNIA') is used to test API endpoints.

** POST data on POSTMAN via the application using 'body parser' (node modules) **

** Save the data to the Database (controllers/users.js) **

** In Mongo Atlas go to 'collections' of Cluster to see added data **

** Add asynch/await **
Asynch function returns a promise.
A Promise is an object that will produce a single value some time in the future.

**-- CRUD Protocol --**

**CREATE**

Create User Controller 'createUser' Method

Test endpoints

Body Parser Middleware

Save Data to DB

Add Async/Await

**READ - UPDATE - DELETE**

Setup Delete  Route

Create 'listAll/SingleUser/updateUser/DeleteUser/' Controller Method

Test End Point using 'Postman'

**-- USE REST API ON A DIFFERENT SITE --**

A-Query API from http://localhost:3000/api/users/ B-Then list out to index.html from the test.js

**Access data from external site**

(1) Add external site info in 'test' folder (index.html,test.css,test.js) to be run using Live Server.

(2) Add CORS dependency to app.js.

**RECAP**

Setup a function in test.js to fetch 'getUsers' to fetch data from 'endpoint' (http://localhost:3000/api/users/)

Also in test.js, the data is then converted to 'JSON' (jsonData)

Add each data object to html element

Parse out endpoint data. CORS allows this from different domains.










