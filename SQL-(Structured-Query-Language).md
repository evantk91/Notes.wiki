## Introduction
* allows for writing queries which define the subset of data you are seeking
* SQL will handle the how to get the data to allow focus on what data you would like
## SQLite
* software that allows users to interact with a relational database
* database is stored in a single file
* allows for a great deal of accessibility
* Drawbacks:
   * poor choice when many different users are updating the table at the same time
   * require some more work to ensure the security of private data
   * does not offer the same functionality as other database systems
   * does not validate data types
* SQLite is used worldwide for testing, development and any other scenario where it makes sense for the database to be on the same disk as the application code
## Node-SQLite
* managing a SQlite database from within JavaScript
* we are going to access a SQLite database
* a package will allow us to open the channels of communication with our SQLite database

   ```
   const sqlite3 = require('sqlite3');
   ```
* this gives us a JavaScript object that we can interact with via methods
* we can open up a new database
  
   ```
   const db = new sqlite3.Database('./db.sqlite');
   ```
* Lets run a query - request for information from the database
* **db.all()** is used to perform the query where all rows are selected

   ```
   db.all("SELECT * FROM Dog WHERE breed='Corgi'", (error, rows) => {
      printQueryResults(rows);
   });
   ```
* **db.get()** is used for retrieval of a single row. If multiple rows match the query, we only return a single result.

   ```
   db.get("SELECT * FROM Dog WHERE owner_name = 'Charlie'", (error, row) => {
      printQueryResults(row);
   })
   ```
* **Placeholders** - part of a SQL query that we want to be interpolated with a variable's contents
* We want the value of the variable to be placed within the SQL query
* we do not need to know precisely the data we are searching for at the time of writing the query

   ```
   const furlength1 = "short";
   const furlength2 = "long";
   const furColor1 = "brown";
   const furColor2 = "grey";

   const findDogByFlur = (length, color) => {
      db.all(
         "SELECT * FROM Dog WHERE fur_length = $furLength AND fur_color = $furColor", 
         {
            $furLength: length,
            $furColor: color
         },
         (error, rows) => {
            printQueryResults(rows);
         }   
      );
   });
   ```