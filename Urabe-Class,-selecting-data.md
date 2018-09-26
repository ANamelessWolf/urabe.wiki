# Selecting data from the database

This section describe `Urabe` Class description when selecting data, for the following examples will be using a table named _USERS_ defined as :

![User table](https://raw.githubusercontent.com/ANamelessWolf/urabe/master/testing/img/user_table.PNG)
## Content

- [select](https://github.com/ANamelessWolf/urabe/wiki/Urabe,-The-database-manager-Insert#select)
- [select_all](https://github.com/ANamelessWolf/urabe/wiki/Urabe,-The-database-manager-Insert#select-all)
- [select_one](https://github.com/ANamelessWolf/urabe/wiki/Urabe,-The-database-manager-Insert#select-one)
- [select_items](https://github.com/ANamelessWolf/urabe/wiki/Urabe,-The-database-manager-Insert#select-items)

## select()

The default selection for the `Urabe` database manager that returns the selection as a web service response. This method is called via `Urabe->select`, this method execute an SQL selection query and parse the data as defined in the given parser, if no parser is specified it uses the parser defined in the `KanojoX::parser`. The web service response is of type `UrabeResponse`.

```php
UrabeResponse function select($sql, $variables = null, $row_parser = null);
```

### select() function description:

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
## select_all()

An alias of select function, execute `select()` with the following parameters.

| Name | value |
| - | - | 
| **`$sql`** | `sprintf('SELECT  *  FROM %s', $table_name)` |
| _`$variables`_ | null |
| _`$row_parser`_ | `$row_parser`|

```php
UrabeResponse function select_all($table_name, $row_parser = null);
```

### select_all() function description:

| Name | Data type | Description |
| - | - | - |
| **`$table_name`** | **string** | The name of the table  |
| _`$row_parser`_ | **MysteriousParser** |The way the rows are fetched via a parser callback.|


**Warnings:** An Exception is thrown if this method is called when no connection to the database is available or if the SQL statement is invalid.

**Example:** Select all users from the table user

```php
//$kanojo variable has been initialized correctly
$urabe = new Urabe($kanojo);
$result = $urabe->select_all("testing.users");
echo json_encode($result);
```
**return:** The same result as the `select()` function.

## select_one()

As the name suggest returns one value a simple string taken the first value found on the first row and firs column, If no values are selected a default value is returned.

```php
string function select_one($sql, $variables = null, $default_val = null);
```

### select_one()  function description:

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
## select_items()

From a SQL selection query this methods returns the values taken from the first selected column. The values are returned in an array with no associative key.

```php
string function select_items($sql, $variables = null);
```

### select_items()  function description:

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
