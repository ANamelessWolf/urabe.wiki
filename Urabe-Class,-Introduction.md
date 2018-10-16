# Introduction

This section descries how to use the database manager to execute SQL statements. The class `Urabe` is initialized using a `KanojoX` connector. `Urabe` database manager is oriented to a web service application and the functions returns a web service response. The class allows to select, insert, update, delete or execute whatever SQL statement that can be run using the `Urabe->query()` function.

To explain the use of this class, a table USER will be used as an example.

![User table](https://raw.githubusercontent.com/ANamelessWolf/urabe/master/testing/img/user_table.PNG)

## Content

The content of the class is divided in the following links click any topic for details.

1. [Execute Query](https://github.com/ANamelessWolf/urabe/wiki/Urabe-Class,-Introduction#executing-a-query)
2. [Table Definition](https://github.com/ANamelessWolf/urabe/wiki/Urabe-Class,-table-definition)
3. [Select](https://github.com/ANamelessWolf/urabe/wiki/Urabe,-The-database-manager#selecting-data-from-the-database)
4. [Insert](https://github.com/ANamelessWolf/urabe/wiki/Urabe-Class,-inserting-data)
5. [Update](https://github.com/ANamelessWolf/urabe/wiki/Urabe-Class,-updating-the-database)
6. [Delete](https://github.com/ANamelessWolf/urabe/wiki/Urabe-Class,-deleting-data)

## Executing a query

To simple execute any query used the function `Urabe->query`, it receives an SQL statement wit or without parameters.

```php
function query($sql, $variables = null)
```

### query() function description:

| Name | Data type | Description |
| - | - | - |
| **`$sql`** | **string** | The SQL statement |
| **`$variables`** | **array** | The SQL place holder values. |

**Warnings:** An Exception is thrown if this method is called when no connection to the database is available or if the SQL statement is invalid.

**Example:** Execute an insert query

```php
//$kanojo variable has been initialized correctly
$urabe = new Urabe($kanojo);
$result = $urabe->query(
"INSERT INTO testing.users (u_name, u_pass) VALUES ($1, $2)"
array("Mike","pass123"));
echo json_encode($result);
```

**return:** The web service response as an encoding _Sting_ of `UrabeResponse` object. You can override the response message via `UrabeResponse->message` before encoding. 

The encoded response is:

```json
{
  "succeed": true,
  "affected_rows": 1,
  "result": [],
  "error": null,
  "query": {
    "sql": "INSERT INTO testing.users (u_name, u_pass) VALUES ($1, $2)",
    "parameters": [
      "Mike",
      "pass123"
    ]
  }
}
```
