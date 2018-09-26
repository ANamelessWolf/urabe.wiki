# Introduction

This section descries how to use the database manager to execute SQL statements. The class `Urabe` is initialized using a `KanojoX` connector. `Urabe` database manager is oriented to a web service application and most of the functions returns a web service response. The class allows to select, insert, update, delete or execute whatever SQL statement that can be run using the `execute()` function.

## Initializing the database connector

This class is constructed using a `KanojoX` class, previously initialized as described in the `KanojoX` section this API supports the functionality to ORACLE, MYSQL and PG. Once this class is constructed an access to the database connector is saved in the property `Urabe::connector`.

### constructor

```php
public function __construct($connector);
```

| Name | Data type | Description |
| - | - | - |
| **`$connector`** | **KanojoX** | The previously initialize `KanojoX` connector. |

**Warnings:** An Exception is thrown if `KanojoX` is not connected or not initialized.

**Example:** Initializing a new instance of Urabe Class

```php
//1: Creates a Kanojo Object used to connect to ORACLE
$kanojo = new ORACLEKanojoX();
$kanojo->init($body->connection);
//2: Create an instance of Urabe connector
$urabe = new Urabe($kanojo);
```

## Content

The content of the class is divided in the following links click any topic for details.

1. [Selecting data from the database](https://github.com/ANamelessWolf/urabe/wiki/Urabe-Class,-selecting-data)
2. [Getting the table definition](https://github.com/ANamelessWolf/urabe/wiki/Urabe-Class,-table-definition)
3. [Inserting data into the database]
4. [Updating data from the database]
5. [Deleting data from the database]
6. [Executing other queries]
