 # First of all create a folder name like **CRUD**
*  Now use cd command go on CRUD folder
*  After that use npm i OR npm init command
* After that use command npm i express
* After that use command npm i nodemon
* After that use command npm i mysql OR npm i mongoose OR  npm i mongodb

===========================================================================================

## Start connection with mysql nodejs
### after that u need to check connection of mysql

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

## Start connection with MongoDB nodejs

