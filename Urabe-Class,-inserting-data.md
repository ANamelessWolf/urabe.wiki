# Inserting data into the database

This section describe `Urabe` Class description when data is inserted into the database, for the following examples will be using a table named _USERS_ defined as :

![User table](https://raw.githubusercontent.com/ANamelessWolf/urabe/master/testing/img/user_table.PNG)

`Urabe` has two main methods to simplify the data insertion, one execute a simple insert an the other inserts multiple records in one query.

## Content

- [insert](https://github.com/ANamelessWolf/urabe/wiki/Urabe-Class,-inserting-data#inserting-one-record)
- [insert_bulk](https://github.com/ANamelessWolf/urabe/wiki/Urabe-Class,-inserting-data#inserting-multiple-records)
- [schemas](https://github.com/ANamelessWolf/urabe/wiki/Urabe-Class,-inserting-data#schemas)

## Inserting one record

To add a single record into a given table using `Urabe`, we don't need to write the SQL Statement, instead we call a function, that receives the name of the table and the values defined as an object.

The values object schema is describe in the [schema section], for inserting a new user we'll need to pass the following object. 

```json
{
  "insert_values": {
    "columns": [
      "u_name",
      "u_pass"
    ],
    "values": {
      "u_name": "addedUser",
      "u_pass": "1234"
    }
  }
}
```

**Note:** The object is decoded using the PHP method `json_decode`. 

```php
UrabeResponse public function insert($table_name, $values);
```

### insert() function description:

| Name | Data type | Description |
| - | - | - |
| **`$table_name`** | **string** | The table name |
| **`$values`** | **object** | The values to insert as key value pair array. |

**Warnings:** An Exception is thrown if this method is called when no connection to the database is available or if the SQL statement is invalid.

**Example:** Insert a new user to the table.

```php
//$kanojo variable has been initialized correctly
$urabe = new Urabe($kanojo);
$user = $body->insert_values;
$result = $urabe->insert("USERS",$user);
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
## Inserting multiple records

To insert more than one record you can use `insert_bulk` method that receives the table name, the column names as an array of strings and the insert values as an array of objects.

The request message

```json
{
  "insert_values": {
    "columns": [
      "u_name",
      "u_pass"
    ],
    "values": [
      {
        "u_name": "bulkUser1",
        "u_pass": "1234"
      },
      {
        "u_name": "bulkUser2",
        "u_pass": "1234"
      }
    ]
  }
}
```

**Note:** The object is decoded using the PHP method `json_decode`. 

```php
UrabeResponse function  insert_bulk($table_name,  $columns,  $values);
```

### insert_bulk() function description:

| Name | Data type | Description |
| - | - | - |
| **`$table_name`** | **string** | The table name |
| **`$columns`** | **string[]** | The table column names as an array of strings |
| **`$values`** | **object[]** | The values to insert as key value pair array. |

**Warnings:** An Exception is thrown if this method is called when no connection to the database is available or if the SQL statement is invalid.

**Example:** Insert a two users into the table.

```php
//$kanojo variable has been initialized correctly
$urabe = new Urabe($kanojo);
$columns = array("U_NAME", "U_PASS");
$users = $body->insert_values;
$result = $urabe->insert_bulk("USERS", $users);
echo json_encode($result);
```

**return:** The web service response as an encoding _Sting_ of `UrabeResponse` object. You can override the response message via `UrabeResponse->message` before encoding. 

The encoded response is:

```json
{
  "succeed": true,
  "affected_rows": 2,
  "result": [],
  "error": null,
  "query": {
    "sql": "INSERT INTO testing.users (u_name, u_pass) VALUES ($1, $2), ($3, $4)",
    "parameters": [
      "Mike",
      "pass123",
      "nameless",
      "pass123"
    ]
  }
}
```

## Schemas

The following schemas are used when inserting data, using the `Urabe Class`

### Insert record schema

```json
{
    "$schema": "http://json-schema.org/draft-07/schema#",
    "$id": "#/insert-template.json",
    "type": "object",
    "title": "The insertion values and column names",
    "description": "The column names with insertion values passed as a key value pair.",
    "properties": {
        "columns": {
            "$id": "#/properties/columns",
            "type": "array",
            "title": "The column names",
            "description": "The name of the columns used in the INSERT.",
            "items": {
                "$id": "#/properties/columns/items",
                "type": "string",
                "title": "Column name",
                "examples": [
                    "id",
                    "user_name",
                    "registration_date"
                ],
                "pattern": "^[a-zA-Z_$0-9]"
            },
            "minItems": 1,
            "uniqueItems": true
        },
        "values": {
            "$id": "#/properties/values",
            "type": "array",
            "title": "The values to insert",
            "description": "The values to insert defined by rows with column key paired value.",
            "items": {
                "$id": "#/properties/values/items",
                "type": "object",
                "title": "Column with paired value",
                "patternProperties": {
                    "^[a-zA-Z_$0-9]+": {
                        "type": [
                            "integer",
                            "number",
                            "string",
                            "boolean",
                            "null"
                        ]
                    }
                },
                "examples": [
                    {
                        "id": 1,
                        "user_name": "Mike",
                        "registration_date": "12-2018"
                    },
                    {
                        "id": 2,
                        "user_name": "Mike Second",
                        "registration_date": "11-2018"
                    }
                ],
                "minItems": 1
            }
        }
    },
    "required": [
        "columns",
        "values"
    ]
}
```

### Column names schema

```json
{
    "$schema": "http://json-schema.org/draft-07/schema#",
    "$id": "#/columns-schema.json",
    "type": "array",
    "title": "The column names",
    "description": "The name of the columns",
    "items": {
        "$id": "#/properties/columns/items",
        "type": "string",
        "title": "Column name",
        "examples": [
            "id",
            "user_name",
            "registration_date"
        ],
        "pattern": "^[a-zA-Z_$0-9]"
    },
    "minItems": 1,
    "uniqueItems": true
}
```

### Table records schema

```json
{
    "$schema": "http://json-schema.org/draft-07/schema#",
    "$id": "#/table-record-schema.json",
    "type": "object",
    "title": "A table record",
    "description": "The definition of a table record, pairing column name with its value",
    "patternProperties": {
        "^[a-zA-Z_$0-9]+": {
            "type": [
                "integer",
                "number",
                "string",
                "boolean",
                "null"
            ]
        }
    },
    "examples": [
        {
            "U_NAME": "Mike",
            "U_PASS": "pass123"
        },
        {
            "id": 2,
            "user_name": "Mike",
            "registration_date": null
        }
    ]
}
```