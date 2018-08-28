
`KanojoX` acts as **Urabe** core, it wraps most common functions of a database and unifies them allowing to work transparently between database without changing our code.

The `KanojoX` class is an abstract class must be inherit by each supported driver, currently the application has compatibility with **ORACLE**, **PG** and **MYSQL**. The connector is composed by a group of connection variables, a module with database basic functionality, a result parser, a database model mapper and an error handler.

## Connection variables

To create a connection each `KanojoX` driver implements a different connection method, that uses all or some of the following variables.

```php
public $host; 		//@var string — Can be either a host name or an IP address.
public $port; 		//@var int — The connection port
public $db_name;  	//@var string — The database name
public $user_name; 	//@var string — The database user name
public $password; 	//@var string — The user name connection password
```

This variables can be initialize calling the `init` method. This method received a decoded JSON object

```php
/*
* @param object $body_json — The request body as decoded JSON object
*/
void public function init($body_json);
```

## Database basic functionality

- **connect** — Opens a database connection and returns the connection object or the connection resource
```php
object public function connect();
```
- **close** — Close the current connection and calls `free_result()` function
```php
void public function close();
```
- **free_result()** — Frees stored result memory for the given statements. Some functions like  `fetch_assoc()` and  `execute()` create statements.

```php
void public free_result(); 
```
- **execute(string $sql,  mixed[] $variables = null)** — Sends a request to execute a prepared statement with given parameters, waits for the result and returns the service response as a **UrabeResponse**.
```php
/*
* @param string $sql The SQL Statement to execute
* @param array $variables The variables to be bind in the prepare statement place holders
*/
UrabeResponse public execute($sql, $variables = null); 
```
	
- **fetch_assoc(string $sql, mixed[] $variables=null)** —  Execute a selection query with or without placeholders, waits for the result and returns an associative array containing the result-set row. Each array entry corresponds to a column of the row and is parsed as defined by the `KanojoX::parser` variable, by default the result is returned associative `colum_name>>column_value`.

```php
/*
* @param string $sql The SQL Statement to execute
* @param array $variables The variables to be bind in the prepare statement place holders
*/
array public fetch_assoc($sql, $variables = null); 
```
	
- **error(object|resource $sender, ConnectionError $error = null)** — Gets the last error message caused by the current connection or a prepare statement. The message is formatted using the executes SQL and other fields configurable in application settings.

```php
/*
* @param string $sql The error source, can be the connection object or the prepare statement
* @param array $error If the error is caused by another error, send the error.
*/
ConnectionError public error($sender, $error = null); 
```

## Result parser

`KanojoX` defined a variable of type `MysteriousParser` that allows to returns the fetched values as defined in the `MysteriousParser` callback.

```php
public $parser; 	//@var MysteriousParser — Set the way the fetch resut is parsed
```

The parser is initialized in the class constructor and can be change before a database `fetch_assoc()` call.

```php
public  function  __construct() {
...
$this->parser = new MysteriousParser();
...
}
```

The parser callback `MysteriousParser::parse_method` is defined with the following body:

```php
/*
* @param MysteriousParser $parser The parser who is executing the parse_method callback
* @param array $result The array where parsed rows are stored
* @param array $row The next row from a query as an associative array
*/
function ($parser, &$result, $row);
```

By default the parser stored the $row associative in the result.

```php
MysteriousParser->parse_method = function ($parser, &$result, $row) {
	array_push($result, $row);
};
```

## Database model mapper

The connector also has the functionality to selects the table definition, each driver define the following methods.
- **get_table_definition_query($table_name)** — Gets the query for selecting the table definition

```php
/* 
* @param string $table_name The table name
*/
string public function get_table_definition_query($table_name);
```

- **get_table_definition_parser()** — Gets the table definition parser for the database connector

```php
MysteriousParser public function get_table_definition_parser();
```

- **get_table_definition_mapper()** — Gets the table definition mapper for the database connector and returns an associative array as `KeyValued<string,string>[]`

```php
array public function get_table_definition_mapper()
```

### Data mapped

The data is mapped using the Mysterious parser and generated table definition mapper that looks like this JSON object example of the first mapped row.

```json
{
	"column_index": 1,
	"column_name": "ID",
	"data_type": "VARCHAR2",
	"char_max_length": 15,
	"numeric_precision": null,
	"numeric_scale": null
}
```

## Error Handler

By default `KanojoX` manage unhandled exceptions and error as web service response. To disable errors and use PHP default configuration, change the following entries in the application settings file [UrabeSettings.php](https://github.com/ANamelessWolf/urabe/blob/nameless-dev/src/UrabeSettings.php).
```php
/**
* @var  bool If sets to true Urabe handles errors, setting a new handler via set_error_handler function
*/
"handle_errors" => true,
/**
* @var  bool If sets to true Urabe handles exceptions, setting a new handler via set_exception_handler function
*/
"handle_exceptions" => true,
```

### Error response format

