# [Urabe Class](https://github.com/ANamelessWolf/urabe-oracle/blob/master/urabe/Urabe.php)
This class works as SQL query wrapper, this class needs a connection Object([Kanojo](https://github.com/ANamelessWolf/urabe-oracle/wiki/Connect-to-Oracle)) to initialize.
```
$kanojo = new KanojoX();
$connector = new Urabe($kanojo);
```
## [Field Definition Class](https://github.com/ANamelessWolf/urabe-oracle/blob/master/urabe/FieldDefinition.php)
This class is specifies a database field column. A field definition must declare a column name `FieldDefinition->$field_name` and a column data type `FieldDefinition->$data_type`. 

The data type is specified on the Oracle documentation [[1](https://docs.oracle.com/cd/B28359_01/server.111/b28318/datatype.htm)].

**Example**: A field definition for a column named _ID_ of _long_ data type.
```
$field = new FieldDefinition("ID", "LONG");
```
This class is needed by the Mysterious Parser.

## [Mysterious Parser Class](https://github.com/ANamelessWolf/urabe-oracle/blob/master/urabe/MysteriousParser.php)
This class is used to specify how selected row is parsed from the database. The parser is called at the moment the data is fetched from the query result. 

To initialize a new parser, it can be done passing an array of `FieldDefinition[]` or calling the static method
`MysteriousParser::create_from_JSON(string json)`.

### Initializing the parser using an array of FieldDefinition[]
```
$fields = array();
array_push($fields, new FieldDefinition("ID", "LONG"));
array_push($fields, new FieldDefinition("U_NAME", "VARCHAR"));
$parser = new MysteriousParser($fields);
```
### Initializing the parser from a JSON String
The JSON string must had the following format
```
{
  "fields": [
    {
      "field_name": "{column_name}",
      "data_type": "{column_type}"
    }
  ]
}
```
**Example**: The following JSON defines two columns _ID_ and _U_NAME_.
```
{
  "fields": [
    {
      "field_name": "ID",
      "data_type": "LONG"
    },
    {
      "field_name": "U_NAME",
      "data_type": "VARCHAR"
    }
  ]
}
```
Using the last example, the JSON is stored in the variable $json and used as a parameter for the static method.
```
$json ='{"fields":[{"field_name":"ID","data_type":"LONG"}]}';
$parser = MysteriousParser::create_from_JSON($json);
```
A JSON string can be created calling the static method `FieldDefinition::encode_json(FieldDefinition[] fields)`.

### Getting the fields definitions from a table

It is also possible to create an array of FieldDefinition from a database table calling the _Urabe_ method `get_table_definition(String $table_name)`. This is the best way to get the fields for the parser because the result is always linked to the table instance.

**Example**: Getting the fields definitions from the table "_USERS_"
```
$kanojo = new KanojoX();
$connector = new Urabe($kanojo);
$fields = $connector->get_table_definition("USERS");
```
## Selecting data
The Urabe class implements a group of SQL Statements that returns a `QueryResult` object. The query result object is composed by the following properties:
* **result** - The selected data saved as an array.
* **query_result** - A Boolean flag that indicates if the query was successful.
* **query** - The SQL query as a string.
* **error** - An error message that occurred during the query execution.

The Urabe select method, has to optional parameters:

* **row parser** - Defined how the data is stored in the result property of the QueryResult object.
* **encode** - A Boolean flag when enabled returns a JSON string otherwise the QueryResult object.

### [Query Result Class](https://github.com/ANamelessWolf/urabe-oracle/blob/master/urabe/QueryResult.php)
The query result JSON object is defined as follow.
```
{
  "result": [],
  "query_result": <bool>,
  "query": <SQL Statement as String>,
  "error": <null or string message>
}
```
**Example**: The result from selecting all users from the USERS table using a Mysterious Parser is: 
_Lets say the table has two users_.

**The parser definition**
```
{
  "fields": [
    {
      "field_name": "ID",
      "data_type": "LONG"
    },
    {
      "field_name": "U_NAME",
      "data_type": "VARCHAR"
    }
  ]
}
```
**The encoded result**
```
{
  "result": [
    {
      "ID": 1,
      "U_NAME": "Michael"
    },
    {
      "ID": 2,
      "U_NAME": "Jhon"
    }
  ],
  "query_result": true,
  "query": "SELECT * FROM USER",
  "error": null
}
```
Now selecting without a parser the data stored is saved with the return value taken directly from the function [oci_fetch_all()](http://php.net/manual/en/function.oci-fetch-all.php). The result will be an array inside an array.

**The encoded result without a parser**
```
{
  "result": {
    "ID":[1,2],
    "NAME":["Mike","Jhon"]
  },
  "query_result": true,
  "query": "SELECT * FROM USER",
  "error": null
}
```