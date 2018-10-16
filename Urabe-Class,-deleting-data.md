
# Delete data from the database

This section describe `Urabe` Class functionality for deleting data, for the following examples will be using a table named _USERS_ defined as follows:

![User table](https://raw.githubusercontent.com/ANamelessWolf/urabe/master/testing/img/user_table.PNG)

`Urabe` simplify the delete process with a method that receives the condition to match in a Delete SQL statement.

## Deleting

To delete some records into a given table using `Urabe`, we don't need to write the SQL Statement, instead we call the function `delete`, and defines a delete condition.

### delete() function description:

```php
UrabeResponse public function delete($table_name, $condition);
```

| Name | Data type | Description |
| - | - | - |
| **`$table_name`** | **string** | The table name |
| **`$condition`** | **string** | The SQL statement update condition. |

**Warnings:** An Exception is thrown if this method is called when no connection to the database is available or if the SQL statement is invalid.

**Example:** Delete an user record

```php
$urabe = new Urabe($kanojo);
$result = $urabe->delete("USERS", "ID = 1");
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
  "query": "DELETE FROM testing.users WHERE id = 1"
}
```

### Delete by field function description:

`Urabe` has an alias function that calls the delete condition, instead of passing the condition it receives a column name and a column value. The condition expects that the column value is equal to the given value.

```php
UrabeResponse public function delete_by_field($table_name, $column_name,  $column_value)
```

| Name | Data type | Description |
| - | - | - |
| **`$table_name`** | **string** | The table name |
| **`$column_name`** | **string** | The name of a column of the table. |
| **`$column_value`** | **mixed** | The value to compare equals to the table name. |

**Warnings:** An Exception is thrown if this method is called when no connection to the database is available or if the SQL statement is invalid.

**Example:** Delete an user record

```php
$urabe = new Urabe($kanojo);
$update_data = $body->update_values;
$result = $urabe->delete_by_field("USERS", "ID", 1);
echo json_encode($result);
```

**return:** The web service response as an encoding _Sting_ of `UrabeResponse` object. You can override the response message via `UrabeResponse->message` before encoding. 

The encoded response is:

```json
{
  "succeed": true,
  "affected_rows": 0,
  "result": [],
  "error": null,
  "query": {
    "sql": "DELETE FROM testing.users WHERE id = $1",
    "parameters": [
      1
    ]
  }
}
```
