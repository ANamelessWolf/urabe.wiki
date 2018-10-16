
# Updating the database

This section describe `Urabe` Class functionality for updating data, for the following examples will be using a table named _USERS_ defined as follows:

![User table](https://raw.githubusercontent.com/ANamelessWolf/urabe/master/testing/img/user_table.PNG)

`Urabe` simplify the update process with a method that receives the update data and a condition to match.

## Content

- [update](https://github.com/ANamelessWolf/urabe/wiki/Urabe-Class,-updating-the-database#updating)
- [schemas](https://github.com/ANamelessWolf/urabe/wiki/Urabe-Class,-updating-the-database#schemas)

## Updating

To update some records into a given table using `Urabe`, we don't need to write the SQL Statement, instead we call the function `update`, that receives the name of the table and the values to update and a condition.

The values to update are defined in the `Table Record Schema` schema described in the [schema section](https://github.com/ANamelessWolf/urabe/wiki/Urabe-Class,-updating-the-database#schemas), for example if we want to update the user name we just need to pass the value associated with a key.

```json
{
  "U_NAME": "Mike-sama"
}
```
**Note:** The object is decoded using the PHP method `json_decode`.

### update() function description:

```php
UrabeResponse public function update($table_name,  $values,  $condition);
```

| Name | Data type | Description |
| - | - | - |
| **`$table_name`** | **string** | The table name |
| **`$values`** | **object** | The data to update as column paired valued. |
| **`$condition`** | **string** | The SQL statement update condition. |

**Warnings:** An Exception is thrown if this method is called when no connection to the database is available or if the SQL statement is invalid.

**Example:** Update the username

```php
$urabe = new Urabe($kanojo);
$update_data = $body->update_values;
$result = $urabe->update("USERS", $update_data,"ID = 1");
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
    "sql": "UPDATE testing.users SET u_name = $1 WHERE id = 1",
    "parameters": [
      "MikeUpdated"
    ]
  }
}
```

### update_by_field() function description:

`Urabe` has an alias function that calls the update condition, instead of passing the condition it receives a column name and a column value. The condition expects that the column value is equal to the given value.

```php
UrabeResponse public function update_by_field($table_name,  $values,  $column_name,  $column_value)
```

| Name | Data type | Description |
| - | - | - |
| **`$table_name`** | **string** | The table name |
| **`$values`** | **object** | The data to update as column paired valued. |
| **`$column_name`** | **string** | The name of a column of the table. |
| **`$column_value`** | **mixed** | The value to compare equals to the table name. |

**Warnings:** An Exception is thrown if this method is called when no connection to the database is available or if the SQL statement is invalid.

**Example:** Update the username

```php
$urabe = new Urabe($kanojo);
$update_data = $body->update_values;
$result = $urabe->update_by_field("USERS", $update_data,"ID", 1);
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
    "sql": "UPDATE testing.users SET u_name = $1 WHERE id = 1",
    "parameters": [
      "MikeUpdated"
    ]
  }
}
```
## Schemas

The following schemas are used when inserting data, using the `Urabe Class`


### Table records schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "#/table-records-schema.json",
  "type": "array",
  "title": "A collection of table records",
  "description": "Define more than one table record",
  "items": {
    "$id": "#/properties/items/table-record",
    "type": "object",
    "title": "A table record",
    "description": "The definition of a table record, pairing column name with its value",
    "$ref": "#/table-record-schema.json"
  },
  "minItems": 1
}
```