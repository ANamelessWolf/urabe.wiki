# Database basic functionality

`KanojoX` defines the connector basic functionality, the connector wraps the driver connection actions and database manipulation. 

## Content

- [connect](https://github.com/ANamelessWolf/urabe/wiki/KanojoX-Class,-database-functionality#connect)
- [close](https://github.com/ANamelessWolf/urabe/wiki/KanojoX-Class,-database-functionality#close)
- [free_result](https://github.com/ANamelessWolf/urabe/wiki/KanojoX-Class,-database-functionality#free_result)
- [execute](https://github.com/ANamelessWolf/urabe/wiki/KanojoX-Class,-database-functionality#execute)
- [fetch_assoc](https://github.com/ANamelessWolf/urabe/wiki/KanojoX-Class,-database-functionality#fetch_assoc)
- [error](https://github.com/ANamelessWolf/urabe/wiki/KanojoX-Class,-database-functionality#error)

## connect()

Initialize a database connection using the default connection settings. When calling this method, expects connection variables are already loaded, to ensure all properties are loaded is recommended initialize them with the `KanojoX::init` method . Once the variables are initialized this method opens a database connection and returns the connection object or the connection resource.

```php
object|resource|ConnectionError public function connect();
```

### connect() function description:

| Name | Data type | Description |
| -------- | - | - |
| **NONE** | - | - |

**Example:** Connect to ORACLE

```php
//1: A new instance of KanjoX of type ORACLEKanojoX
$kanojo  =  new  ORACLEKanojoX();
$kanojo->owner  =  $body->owner;
//2: Initialize the connection before calling the connect method
$kanojo->init($body->connection);
//3: Connect to the Database
$conn  =  $kanojo->connect();
```
**return:** The connection object or a `ConnectionError` if the connection data is not valid to open the connection.

**Note:** Once connected, the current connection can be accessed via the connection property `KanojoX->connection`.

## close()

This method closes the current connection and calls `free_result()` method, it's recommended used only when multiple connections exists and the connection wants to be closed before the object is destructed. By default the `__destruct` method executes this method, if the object was already closed, the `__destruct` does nothing.

```php
bool public function close();
```

### close() function description:

| Name | Data type | Description |
| -------- | - | - |
| **NONE** | - | - |

**Example:** Close the connection to ORACLE

```php
$is_closed =  $kanojo->close();
```
**return:** True if the connection is closed otherwise false.

**Warnings:** An Exception is thrown if this method is called when no connection to the database is available.

## free_result()

Frees stored result memory for the given statements. Methods like `fetch_assoc()` and `execute()` create stored result memory.

```php
void public free_result();
```

### free_result() function description:

| Name | Data type | Description |
| -------- | - | - |
| **NONE** | - | - |

**Example:** Free stored result memory

```php
$is_closed =  $kanojo->free_result();
```
**return:** _void_

## execute()

Execute a prepared statement with or without parameters, waits for the result and returns it as a web service response of type `UrabeResponse`.

```php
UrabeResponse public execute($sql, $variables = null);
```

### execute() function description:

| Name | Data type | Description |
| ------- | ------ | - |
| **`sql`** | **string** | The SQL Statement to execute |
| _`$variables`_ | **mixed[]** | The colon-prefixed bind variables placeholder values used in the statement in order. |


**Example:** Inserts a new row

```php
$kanojo  =  new  ORACLEKanojoX();
$result = $kanojo->execute("INSERT INTO TABLE_NAME(ID, COLUMN_NAME) VALUES(?,?)",
array(1, "data"));
echo json_encode($result);
```
**return:** The query result as a web service response

The echo output:

```json
{
  "succeed": true,
  "affected_rows": 1,
  "result": [],
  "error": null,
  "query": {
    "sql": "INSERT INTO TABLE_NAME(ID, COLUMN_NAME) VALUES(?,?)",
    "parameters": [
      1,
      "data"
    ]
  }
}
```

## fetch_assoc()

Execute a selection query with or without placeholders, waits for the result and returns an associative array containing the resulting set. Each row entry is parsed using the `KanojoX->parser` property, by default the parser return its values associative `column_name>>column_value`.

```php
array public fetch_assoc($sql, $variables = null);
```

### fetch_assoc() function description:

| Name | Data type | Description |
| ------- | ------ | - |
| **`sql`** | **string** | The SQL Statement to execute |
| _`$variables`_ | **mixed[]** | The colon-prefixed bind variables placeholder values used in the statement in order. |

**Example:** Selects some data

```php
$kanojo  =  new  ORACLEKanojoX();
$result = $kanojo->fetch_assoc("SELECT * FROM USER");
echo json_encode($result);
```
**return:** The selected data with the parser format

```json
[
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
]
```

## error()

Gets the last error message caused by the current connection or a prepare statement. The message is formatted using fields configurable in application settings. This function is used internally but has to be implemented in each connection driver. 

To select the last error call the method `Kanojo->get_last_error()`.

### error() function description:

| Name | Data type | Description |
| ------- | ------ | - |
| **`sql`** | **string** | The SQL Statement to execute |
| _`$error`_ | **ConnectionError** | The connection error that cause this error |

```php
ConnectionError public error($sql, $error= null);
```

**Example:** Print some error

```php
trigger_error('Trigger Error', E_USER_WARNING);
return  $kanojo->get_last_error();
```
**return:** The connection error

The output result

```json
{
  "code": 512,
  "message": "Trigger Error",
  "sql": null,
  "file": "C:\\xampp\\htdocs\\urabe\\testing\\utils\\KanojoXTestUtils.php",
  "line": 106
}
```
