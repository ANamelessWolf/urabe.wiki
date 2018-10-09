# Error and Exception Handling

`Urabe` manage errors and exception using `KanojoX`, unhandled exceptions and non fatal error as returned as web service response. Errors and Exception handling are configure in the configuration file, [UrabeSettings.php](https://github.com/ANamelessWolf/urabe/blob/master/src/UrabeSettings.php).

## Configuration settings

The following setting configure the web service response format. To modify the current configuration setting it can be access from the static property `KanojoX::$settings`.

| Settings |  Type | Default |  Description |
| -------- | ------------ | -------- | ------------ |
| **handle_errors** | _bool_  | `true` | If sets to true `Urabe` handles errors as defined in the `KanojoX` Class |
| **handle_exceptions** | _bool_  | `true` | If sets to true `Urabe` handles exceptions as defined in the `KanojoX` Class |
| **show_error_details** | _bool_  | `true` | If sets to true and `Urabe` handles exceptions, the error details such as file, line, error code and context are shown in the response |
| **show_error_context** | _bool_  | `false` | If sets to true and `Urabe` handles exceptions, the error context is shown in the response |
| **enable_stack_trace** | _bool_  | `false` | If sets to true and `Urabe` handles exceptions, the stack trace will be added to the response |
| **add_query_to_response** | _bool_  | `true` | If sets to true `Urabe` adds the last executed SQL statement in to the response |
| **hide_exception_error** | _bool_  | `false` | If sets to true and `Urabe` adds the last executed error to the service response |


## Error Handler

`KanojoX` function `error_handler` is used to handling errors during run time, it catches a none fatal error or when triggering an error under certain conditions ([trigger_error()](https://php.net/manual/en/function.trigger-error.php)). By default the errors are saved as `ConnectionError` objects and stored in the `KanojoX::$errors` static property.

To access the last error:

```php
ConnectionError public function get_last_error();
```

Accessing the error from any class

```php
$err_index = sizeof(KanojoX::$errors) - 1;   //Selecting last error
$error = KanojoX::$errors[$err_index];
```

**Example:** Triggering and retrieving the last executed error.

```php
trigger_error('Trigger Error', E_USER_WARNING);
$error = $kanojo->get_last_error();
```

## Exception Handler

`KanojoX` treats unhandled exception as a `400 HTTP RESPONSE`, when an exception is executed in any part of the API, the method `KanojoX->exception_handler` is called. Allowing `KanojoX` to handle `exceptions` make easier to debug and manage errors in the view.

**Example:**  This is a message response from an SQL exception with full details.

```json
{
  "message": "Bad query: ORA-00942: table or view does not exist",
  "result": [],
  "size": 0,
  "error": {
    "query": "SELECT * FROM table_name WHERE id = 1",
    "code": 942,
    "file": "C:\\xampp\\htdocs\\urabe\\src\\ORACLEKanojoX.php",
    "line": 177,
    "err_context": [
      {
        "error": {
          "message": "oci_execute(): ORA-00942: table or view does not exist",
          "code": 2,
          "file": "C:\\xampp\\htdocs\\urabe\\src\\ORACLEKanojoX.php",
          "line": 171,
          "err_context": {
            "sql": "SELECT * FROM table_name WHERE id = 1",
            "variables": null,
            "rows": [],
            "class": "oci8 statement"
          }
        }
      }
    ]
  },
  "stack_trace": "#0 C:\\xampp\\htdocs\\urabe\\testing\\KanojoXTestUtils.php(29): ORACLEKanojoX->fetch_assoc('SELECT ADDR_ID,...')\n#1 C:\\xampp\\htdocs\\urabe\\testing\\KanojoXTester.php(28): test_fetch_assoc_no_params(Object(ORACLEKanojoX), Object(stdClass))\n#2 {main}"
}
```

**Example:**  This is a message response from an SQL exception formatted for a staging environment.

```json
{
  "message": "Bad query: ORA-00942: table or view does not exist",
  "result": [],
  "size": 0,
  "error": null
}
```