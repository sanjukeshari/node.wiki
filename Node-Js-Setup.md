 # First of all create a folder name like **CRUD**
*  Now use cd command go on CRUD folder
*  After that use npm i OR npm init command
* After that use command npm i express
* After that use command npm i nodemon
* After that use command npm i mysql OR npm i mongoose OR  npm i mongodb

===========================================================================================

### Start connection with mysql nodejs
### after that u need to check connection of mysql
**create a file name config.js**
 const mysql = require('mysql'); //Import the express dependency

const con=mysql.createConnection({
    host:"localhost",
    user:"username",
    password:"123456",
    database:"databasename",
});

con.connect((err)=>{
 if(err){
    console.warn("error");
 }
});

module.exports = con;

**Now create a file name with mysqlindex.js**

const express = require('express'); //Import the express dependency
const con = require("./config");
const app = express();              //Instantiate an express app, the main work horse of this server

app.get("/", (req, resp) => {
  con.query("SELECT TBL_LOGIN_ID,TBL_LOGIN_CONTACTPERSON,TBL_LOGIN_STATUS FROM tbl_logins WHERE TBL_LOGIN_STATUS='Active' AND TBL_LOGIN_ID=1 LIMIT 1", (err, result) => {
      if (err) {
          resp.send("error");
      } else {
          const parentId = result[0].TBL_LOGIN_ID;

          con.query("SELECT TBL_LOGIN_ID FROM tbl_logins WHERE TBL_LOGIN_STATUS='Active' AND FK_PARENTUSERID=?", parentId, (err1, childIds) => {
              if (err1) {
                  resp.send("error");
              } else {
                  resp.send({ childIds, data: result });
              }
          });
      }
  });
});

 

app.listen(5000);

===========================================================================================

### Start connection with MongoDB nodejs
**create a file name connectDB.js**

const mongoose = require('mongoose');

const connectDB = async () => {
  try {
    const conn = await mongoose.connect('mongodb://127.0.0.1:27017/crud', {
      useNewUrlParser: true,
      useUnifiedTopology: true,
      useCreateIndex: true,
      useFindAndModify: false
    });
    console.log(`MongoDB connected: ${conn.connection.host}`);
  } catch (error) {
    console.error('MongoDB connection error:', error);
    process.exit(1); // Exit the process if unable to connect to MongoDB
  }
};

module.exports = connectDB;

**Now create a file name index.js||mongodbindex.js**

const express = require('express');
const mongoose = require('mongoose');
const connectDB = require('./connectDB'); // Assuming your connectDB function is in connectDB.js

const app = express();

// Connect to MongoDB
connectDB()
  .then(() => {
    console.log('MongoDB connected');
    // Your code that depends on the MongoDB connection should go here
  })
  .catch(error => {
    console.error('MongoDB connection error:', error);
    process.exit(1); // Exit the process if unable to connect to MongoDB
  });

// Define your routes and middleware here

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});

