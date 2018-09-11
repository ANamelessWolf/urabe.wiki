
# Introduction
This section descries how to use the database manager to execute SQL statements. The class `Urabe` is initialized using a `KanojoX` connector. `Urabe` database manager is oriented to a web service application and most of the functions returns a web service response. The class allows to select, insert, update, delete or execute whatever SQL statement that can be run using the `execute()` function.

## Initializing the database connector
This class is constructed using a `KanojoX` class, previously initialized as described in the KanojoX section this API supports the functionality to ORACLE, MYSQL and PG. Once this class is constructed an access to the database connector is saved in the property `Urabe::connector`.

## Content

1. [Select](https://github.com/ANamelessWolf/urabe/wiki/Urabe,-The-database-manager#selecting-data-from-the-database)
	1. [select()](https://github.com/ANamelessWolf/urabe/wiki/Urabe,-The-database-manager#selecting-data-from-the-database)
	2. [select_one()](https://github.com/ANamelessWolf/urabe/wiki/Urabe,-The-database-manager#select_one)
	3. [select_items()](https://github.com/ANamelessWolf/urabe/wiki/Urabe,-The-database-manager#select_items)

## Selecting data from the database

For the following examples will be using a table named _USERS_ defined as follows:

![User table](https://raw.githubusercontent.com/ANamelessWolf/urabe/master/testing/img/user_table.PNG)

### select()

The default selection for the `Urabe` database manager that returns the selection as a web service response. This method is called via `Urabe->select`, this method execute an SQL selection query and parse the data as defined in the given parser, if no parser is specified it uses the parser defined in the `KanojoX::parser`. The web service response is of type `UrabeResponse`.

```php
UrabeResponse function select($sql, $variables = null, $row_parser = null);
```

#### select() function description:

| Name | Data type | Description |
| - | - | - |
| **`$sql`** | **string** | The SQL statement |
| _`$variables`_ | **string[]** | The colon-prefixed bind variables placeholder values used in the statement in order. |
| _`$row_parser`_ | **MysteriousParser** |The way the rows are fetched via a parser callback.|


**Warnings:** An Exception is thrown if this method is called when no connection to the database is available or if the SQL statement is invalid.

**Example:** Select all users from the table user

```php
//$kanojo variable has been initialized correctly
$urabe = new Urabe($kanojo);
$result = $urabe->select("SELECT * FROM testing.users");
echo json_encode($result);
```
**return:** The web service response as an encoding _Sting_ of `UrabeResponse` object. You can override the response message via `UrabeResponse->message` before encoding. 
The encoded response.

```json
{
  "message": "Data selected from user table",
  "result": [
    {
      "id": "1",
      "u_name": "user1",
      "u_pass": "pass123"
    },
    {
      "id": "2",
      "u_name": "user2",
      "u_pass": "pass124"
    }
  ],
  "size": 2,
  "error": null,
  "query": "SELECT * FROM testing.users"
}
```

### select_one()

As the name suggest returns one value a simple string taken the first value found on the first row and firs column, If no values are selected a default value is returned.

```php
string function select_one($sql, $variables = null, $default_val = null);
```

#### select_one()  function description:

| Name | Data type | Description |
| - | - | - |
| **`$sql`** | **string** | The SQL statement |
| _`$variables`_ | **string[]** | The colon-prefixed bind variables placeholder values used in the statement in order. |
| _`$default_val`_ | **string** |The return value if nothing is selected.|

**Warnings:** An Exception is thrown if this method is called when no connection to the database is available or if the SQL statement is invalid.

**Example:** Select the `id` for user2

```php
//$kanojo variable has been initialized correctly
$urabe = new Urabe($kanojo);
$result = $urabe->select_one("SELECT id FROM testing.users WHERE u_name = ?", array('user2'));
echo $result;
```
**return:**  The selected value as _String_ value

The output result:

```
2
```
### select_items()

From a SQL selection query this methods returns the values taken from the first selected column. The values are returned in an array with no associative key.

```php
string function select_items($sql, $variables = null);
```
#### select_items()  function description:

| Name | Data type | Description |
| - | - | - |
| **`$sql`** | **string** | The SQL statement |
| _`$variables`_ | **string[]** | The colon-prefixed bind variables placeholder values used in the statement in order. |

**Warnings:** An Exception is thrown if this method is called when no connection to the database is available or if the SQL statement is invalid.

**Example:** Select the all user names(`u_name` ) from for user2

```php
//$kanojo variable has been initialized correctly
$urabe = new Urabe($kanojo);
$result = $urabe->select_items("SELECT u_name FROM testing.users");
var_dump ($result);
```
**return:**  The selected value as an array.

The output result:

```php
array(2) {
  [0]=>
  string(5) "user1"
  [1]=>
  string(5) "user2"
}
```


# Inserting Records into a Table
## Inserting one record
To add one record to a table using the Urabe class you don't need to use a SQL Statement only two arrays, the first array must be the list to define which fields to put the data in, and the second array must contain the data itself.
And optional parameter is given to define the output, the result is returned as a QueryResult object or as encoded JSON string.
The Urabe insert method 
```
QueryResult|String insert(string $table_name, string[] $fields, mixed[] $values, bool $encode = true)
```
**Example**: Inserting a new user to the table.
```
$kanojo = new KanojoX();
$connector = new Urabe($kanojo);
$fields_def = array("U_NAME", "U_PASS");
$fields_data = array("Jen", "2018abc");
$result = $connector->insert("USERS", $fields_def, $fields_data);
echo $result;
$connector->close();
```
*The printed result will be*
```
{
  "result": [],
  "query_result": true,
  "query": "INSERT INTO USERS("U_NAME", "U_PASS") VALUES ('Jen', '2018abc')",
  "error": null
}
```
## Inserting more than one record
To insert more than one record you can use `insert_bulk` method that receives the table name, an array that define the list of field names to put the data in, and the records as a double array, each record size must match the field array size. This function also has an optional parameter that defines the type of output, the result is returned as a QueryResult object or as encoded JSON string.
The Urabe insert_bulk method 
```
QueryResult|String insert_bulk(string $table_name, string[] $fields, mixed[][] $values, bool $encode = true)
```
**Example**: Inserting two users to the table.
```
$kanojo = new KanojoX();
$connector = new Urabe($kanojo);
$fields_def = array("U_NAME", "U_PASS");
$fields_data = array(array("Jen", "2018abc"), array("Jack", "2349hg"));
$result = $connector->insert_bulk("USERS", $fields_def, $fields_data);
echo $result;
$connector->close();
```
*The printed result will be*
```
{
  "result": [],
  "query_result": true,
  "query": "INSERT INTO USERS(U_NAME,U_PASS) SELECT 'Jen','2349hg' FROM DUAL UNION ALL SELECT 'Jack','2018abc' FROM  DUAL",
  "error": null
}
```
# Updating Records in a Table
Similar to the Urabe `insert` method, the `update` method needs a table name, an array of field names to define which fields to put the data in, a second array must defines the contain the data to update and a condition to limit the number of records changed. The condition must define a SQL Statement that returns a boolean value in string format.  Also an optional parameter is given to define the output, the result is returned as a QueryResult object or as encoded JSON string.
The Urabe update method 
```
QueryResult|String update(string $table_name, string[] $fields, mixed[] $values,string $condition, bool $encode = true)
```
**Example**: Updating a user password by id
```
$kanojo = new KanojoX();
$connector = new Urabe($kanojo);
$fields_def = array("U_PASS");
$fields_data = array("newPassword");
$condition = "ID = 1";
$result = $connector->update("USERS", $fields_def, $fields_data, $condition);
echo $result;
$connector->close();
```
*The printed result will be*
```
{
  "result": [],
  "query_result": true,
  "query": "UPDATE USERS SET U_PASS = 'newPassword' WHERE ID = 1",
  "error": null
}
```
## Updates via field condition
Update a record defining a condition where a field must be equals to a value. This method instead of using a SQL statement condition, it receives a field name and the value to be equal.
```
QueryResult|String update_by_field(string $table_name, string[] $fields, mixed[] $values, string $field_name, mixed value, bool $encode = true)
```
This method is a wrapped version of the `update` method.

**Example**: Updating a user password by id
```
$kanojo = new KanojoX();
$connector = new Urabe($kanojo);
$result = $connector->update_by_field("USERS", $fields_def, $fields_data, "ID", 1);
echo $result;
$connector->close();
```
*The printed result will be*
```
{
  "result": [],
  "query_result": true,
  "query": "UPDATE USERS SET U_PASS = 'newPassword' WHERE ID = 1",
  "error": null
}
```
# Deleting Records from a Table
To delete a record Urabe needs a table name and a condition to limit the number of records to delete. The condition must define a SQL Statement that returns a boolean value in a string format. Also an optional parameter is given to define the output, the result is returned as a QueryResult object or as encoded JSON string.
The Urabe delete method 
```
QueryResult|String delete(string $table_name,string $condition, bool $encode = true)
```
**Example**: Delete a user password by id
```
$kanojo = new KanojoX();
$connector = new Urabe($kanojo);
$condition = "ID = 1";
$result = $connector->delete("USERS", $condition);
echo $result;
$connector->close();
```
*The printed result will be*
```
{
  "result": [],
  "query_result": true,
  "query": "DELETE FROM USERS WHERE ID = 1",
  "error": null
}
```
## Deletes via field condition
Deletes a record defining a condition where a field must be equals to a value. This method instead of using a SQL statement condition, it receives a field name and the value to be equal.
```
QueryResult|String delete_by_field(string $table_name, string $field_name, mixed value, bool $encode = true)
```
This method is a wrapped version of the `delete` method.

**Example**: Updating a user password by id
```
$kanojo = new KanojoX();
$connector = new Urabe($kanojo);
$condition = "ID = 1";
$result = $connector->delete_by_field("USERS", "ID", 1);
echo $result;
$connector->close();
```
*The printed result will be*
```
{
  "result": [],
  "query_result": true,
  "query": "DELETE FROM USERS WHERE ID = 1",
  "error": null
}
```
# Running any query
To run any SQL Statement Urabe uses the method `query`, that receives the statement as string and an optional parameter to define the output, the result is returned as a QueryResult object or as encoded JSON string.
```
QueryResult|String query(string $query, bool $encode = true);
```
**Example**: Updating a user password by id using the query method
```
$kanojo = new KanojoX();
$connector = new Urabe($kanojo);
$result = $connector->query("UPDATE USERS SET U_PASS = 'newPassword' WHERE ID = 1");
$connector->close();
```
