* **relational database** - tables reference each other
* core building blocks
   * schema - blueprint defining all tables, columns, and relationships
   * tables - organizes data into columns and rows
   * column - defines specific attributes for the data
   * row - represents single complete record
* connecting data:
   * **primary key** - unique identifier for each row, never empty
   * **foreign key** - column in one table that points to the primary key of another
   * **relationship** - links foreign key to primary key
* **transaction**
   * sequence of operations into "all or nothing" unit
   * if any step in transaction fails, the database automatically rolls back
---------------------------
Room
* Android devices run SQLite databases
* Room is an **object-relational mapper**
   * abstraction layer over SQLite
   * provides **compile-time validation** for your SQL
* Core components
   * **entity** - kotlin data class that represents a specific database table
   * **DAO** - interface for defining data operations
   * **database class** - central container that registers entities and DAOs