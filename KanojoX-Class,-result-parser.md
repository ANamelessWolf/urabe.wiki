# Result parser

`KanojoX` defined a property of type `MysteriousParser` that allows to returns the fetched values as defined in the `MysteriousParser` callback.

| Access | Var | Data type | Description |
| -------- | ---- | ----------- |--------|
| public | **$parser** | _MysteriousParser _ | Defines  the way the result data is parsed |

As soon the class is constructed a default parser is defined

```php
public function __construct() {
	$this->parser = new MysteriousParser();
}
``` 

The parser can be changed at any moment before a `fetch_assoc` function call, if you see the body of any implemented `fetch_assoc` you will notice the following line.

For example let see the code for the class `PGKanojoX->fetch_assoc`

```php
$rows  =  array(); //Here the selected rows are stored
...
while ($row  =  pg_fetch_assoc($ok))
	$this->parser->parse($rows, $row);
...
return $rows;
```

As you can see the parser receive the fetched `$row` parse it values with the method `MysteriousParser->parse` and store the parsed result in the row collection `$rows`.


## MysteriousParser Class

This class defines a parser used in the associative fetch of some SQL selection query result. This class contemplates two ways to parsed data with a table definition or with some special customization.

Lets call this parser methods

- [The Table definition method](https://github.com/ANamelessWolf/urabe/wiki/KanojoX-Class,-result-parser#table-definition-method)
- [The Special customization method](https://github.com/ANamelessWolf/urabe/wiki/KanojoX-Class,-result-parser#the-special-customization-method)

Optional while parsing the column names can be renamed using  a column map array that defines the column name mapping. The mapped values are passed as a key value pair, where the key is the database column name and the value is the desired name.

### MysteriousParser properties

| Access | Var | Data type | Description |
| -------- | ---- | ----------- |--------|
| public | **$table_definition** | _FieldDefinition[]_ | The table columns definitions as an array of `FieldDefinition`. |
| public | **$column_map** | _string[] _ | Defines how the columns are mapped to the message response, if null the columns maintains the database column names. This values are case sensitive |
| public | **$parse_method** | _callback_ | The parse method, defined as an anonymous function |

### Initializing the parser

The constructor create two default parse methods depending on the constructor input parameters.

#### __construct()

| Name | Data type | Description |
| ------- | ------ | - |
| _`$table_definition  `_ | **FieldDefinition[]** | The table fields definition.  |

```php
public  function  __construct($table_definition  =  null)
```
### Table definition method

When table definition is presented in the constructor the fetched data is parsed using the `parse_with_field_definition` function.

```php
//Table definition method
public  function  __construct($table_definition  =  null){
...
	$this->parse_method  =  function ($parser, &$result,  $row) {
		$this->parse_with_field_definition($result, $row);
	};
...
}
```

The table definition method parses only the columns defined in the table definition array and map the column names if `column_map` is available.

#### parse_with_field_definition() function description

| Name | Data type | Description |
| ------- | ------ | - |
| _`$result`_ | **array[]** | The collection of rows where the parsed rows are stored  |
| _`$row`_ | **mixed[]** | The selected row picked from the fetch assoc process.

```php
public function parse_with_field_definition(&$result, $row);
```
**Example:** 

We have the following table definition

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
  }
]
```

While fetching we select the following row

```php
$row = array("id"=>115, "u_name"=>"Mike", "pass"=>"u_pass123", "register_year"=>2018);
``` 

With no mapping the parsed row will return 

```php
$row = array("id"=>115, "u_name"=>"Mike");
``` 

Defining the following column mapping the result will be

```php
//Define the mapping updating the Mysterious parser column_map property
$parser->column_map = array("id"=>"user_id", "u_name"=>"user_name");
...
$row = array("user_id"=>115, "user_name"=>"Mike");
```

### The Special customization method

When table definition is not presented in the constructor the fetched data is parsed using the callback stored in the property `$parse_method`.

The callback `MysteriousParser->parse_method` has the following body:

| Name | Data type | Description |
| ------- | ------ | - |
| _`$parser`_ | **MysteriousParser** | Reference the parser instance, that is executing the parsing callback  |
| _`&$result`_ | **array[]** | The row collection, where the parsed rows are stored  |
| _`$row`_ | **mixed[]** | The selected row picked from the fetch assoc process.


```php
function ($parser, &$result, $row);
```

By default the constructor defined the following parser

```php
MysteriousParser->parse_method = function ($parser, &$result, $row) {
    array_push($result, $row);
};
```

**Note:** Column mapping only is available in costume parser, and is accessed by `$parser->column_map`. A simple example for using a costume parser with column mapping.

```php
MysteriousParser->column_map = array("id"=>"user_id", "u_name"=>"user_name");
MysteriousParser->parse_method = function ($parser, &$result, $row) {
	$mapping = $parser->column_map;
	$mapped_row = array();
	foreach ($row  as  $column_name  =>  $column_value){
		$key  =  $mapping[$column_name];
		$mapped_row[$key] =$column_value;
	}
    array_push($result, $mapped_row);
};
```
