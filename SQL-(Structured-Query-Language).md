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
* **db.run()** is used to run SQL commands that do not return rows
   * db.run() may attach properties to the this keyword within the scope of the callback
   * for example, when INSERTing a row, a callback to db.run() will be able to access **this.lastID **

   ```
   db.run('INSERT INTO TemperatureData (location, year) VALUES ($location, $year)', {
      $location: newRow.location,
      $year: newRow.year
   }, function(error) {
      console.log(this.lastID);   
   });
   ```
* Error handling
   * we always pass the Error object as the first argument to the callback
   * if the error occurs, we can handle it

   ```
   db.run('INSERT INTO TemperatureData (location, year, temp_avg) VALUES ($location, $year, $tempAvg)', {
      $location: newRow.location,
      $year: newRow.year,
      $tempAvg: newRow.tempAvg
   }, function(error) {
      if(error) {
         return console.log(error);
      }
      console.log(this.lastID);
   });
   ```
* **db.each()** takes a query and a callback that it performs on each row returned from the query
   * useful technique for transforming or updating rows
   * useful for memory management
   * optionally takes a second callback which is _called after all queries are completed_

   ```
   db.each('SELECT * FROM Dog WHERE breed = 'Labrador'', 
      (error, row) => {
         console.log(`${row.name} is a good dog`);
      },
      (error, numberOfRows) => {
         console.log(`There were ${numberOfRows} good dogs`);   
      }
   });
   ```
* We can create a table using **db.run()**
   * we can include DROP TABLE IF EXISTS so that we wont run into an error telling us the table already exists

   ```
   db.run('CREATE TABLE Average (id INTEGER PRIMARY KEY, year INTEGER NOT NULL, temperature REAL NOT NULL)', logNodeError);
   averageTemperatureByYear.forEach(row => {
      db.run('INSERT INTO Average (year, temperature) VALUES ($year, $temp)', {
         $year: row.year,
         $temp: row.temperature
      }, err => {
         if(err)  {
            console.log(err);
         }
      })
   });
   ```
* the above code triggers errors since the data is being inserted into a table that doesn't exist yet
* if we want items to happen chronologically, we can use a **db.serialize()**:

   ```
   db.serialize(() => {
      db.run('DROP TABLE Dog');
      db.run('CREATE TABLE Dog');
      db.run('INSERT INTO Dog (breed, name, owner) VALUES ('Dachshund', 'Spike', 'Elizabeth')');
   });
   ```