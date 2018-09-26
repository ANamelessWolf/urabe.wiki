# Getting a table definition

`Urabe` has the functionality that allows to select the table definition used to create a `MysteriousParser`. The table definition is returned as an array of `FieldDefinition`. For this example will continue using the table named _USERS_ defined as :

![User table](https://raw.githubusercontent.com/ANamelessWolf/urabe/master/testing/img/user_table.PNG)

```php
FieldDefinition[] function get_table_definition($table_name);
```

#### get_table_definition() function description:

| Name | Data type | Description |
| - | - | - |
| **`$table_name`** | **string** | The name of the table  |

**Warnings:** An Exception is thrown if this method is called when no connection to the database is available or if the SQL statement is invalid.

**Example:** Select the table definition for USERS table

```php
//For this test the connector is made for PG database
$kanojo  =  new  PGKanojoX();
$kanojo->init($body->connection);
$urabe->connector->schema = "testing";
//Initializing Urabe
$urabe = new Urabe($kanojo);
$result = $urabe->get_table_definition("users");
echo json_encode($result);
```

The output result:

```json
[
  {
    "column_index": 1,
    "column_name": "id",
    "data_type": "integer",
    "char_max_length": null,
    "numeric_precision": 32,
    "numeric_scale": 0
  },
  {
    "column_index": 2,
    "column_name": "u_name",
    "data_type": "character varying",
    "char_max_length": 45,
    "numeric_precision": null,
    "numeric_scale": null
  },
  {
    "column_index": 3,
    "column_name": "u_pass",
    "data_type": "character varying",
    "char_max_length": 45,
    "numeric_precision": null,
    "numeric_scale": null
  }
]
```