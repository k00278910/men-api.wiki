**Project Steps**
npm init -y (set up project, create package.json)
touch .gitignore

**Set Up Express & Nodemon dev dependency**
npm install -D express nodemon
touch app.js (creates file)
-In package.json (in scripts)
 "start": "nodemon app.js"

-In app.js ()
// set express server routes - listen port 3000
const express = require('express');
const app = express();
app.listen(3000,()=>{console.log('listen on port 3000');});


