# class MONO_DB
**MONO_DB** - is a static mono **core** class for communicating with the database.  
Uses PDO.

***

Includes the following features:
* Insert (table, data) - allows you to insert fields into a table
* Update (table, data, where) - updates the data in the field
* Delete (table, where) - deletes the field
* Select (table, columns, where) - selects data
* CreateTable (name, data) - creates a table
* Drop (table) - drops a table
* Exists (table, where) - checks for the existence of a field
* ExistsTable (table) - Checks for table existence
* Query (sql) - regular query
* TableName ($ table) - allows you to get the name of the table with a prefix

***

* table - the name of the table
* data - an array with data
* where - a filtering string as in sql
* columns - columns in the table

*All functions already include prefixing with the 'TableName' function.

***

### Examples:

Creating a table

    MONO_DB::CreateTable ("users", array (
        "login" => "varchar (512)",
        "password" => "varchar (1024)"
    ));

Inserting data into a table

    MONO_DB::Insert ("users", array (
        "login" => "admin",
        "password" => "1234"
    ));

Dropping a table  
    `MONO_DB::Drop ("users")`