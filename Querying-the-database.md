# Urabe Class
This class works as SQL query wrapper, this class needs a connection Object([Kanojo](https://github.com/ANamelessWolf/urabe-oracle/wiki/Connect-to-Oracle)) to initialize.

´$kanojo = new KanojoX();´
$connector = new Urabe($kanojo);

## Field Definition Class
This class is used to specify a database field column, must defined a column name (property $field_name) and a column data type (property $data_type). The data type is specified on the Oracle documentation [[1](https://docs.oracle.com/cd/B28359_01/server.111/b28318/datatype.htm)].
Example this line creates a field definition for a column named ID of long data type.
$field = new FieldDefinition("ID", "LONG");

This class is used on the Mysterious Parser, that is class that has the objective to fetch an array result in to a static object.

## Mysterious Parser Class
This class is used to specify a database parser that is called at the moment the query result is fetched. To initialize a new parser it can be done passing an array of FieldDefinition or calling the static method
MysteriousParser::create_from_JSON(string json).

### Initializing using an array
$fields = array();
array_push($fields, new FieldDefinition("ID", "LONG"));
array_push($fields, new FieldDefinition("U_NAME", "VARCHAR"));
$parser = new MysteriousParser($fields);

### Initializing from a JSON String
The JSON must had the following format
{
  "fields": [
    {
      "field_name": "{column_name}",
      "data_type": "{column_type}"
    }
  ]
}
Example: Creating a JSON parser that defines two fields ID an U_NAME.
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
In this example the $json string is written on the code an passed on the static method.
$json ='{"fields":[{"field_name":"ID","data_type":"LONG"}]}';
$parser = MysteriousParser::create_from_JSON($json);

You can create a JSON string calling the static method FieldDefinition::encode_json(FieldDefinition[] fields) and passing an array of fields.

### Getting the table fields definitions

It is also possible to create an array of FieldDefinition from a database table calling the Urabe method get_table_definition(String $table_name). This is the best way to get the field definitions for a parser because the fields are linked to the table instance.

Example: Get the fields definitions from the table "USERS"
$kanojo = new KanojoX();
$connector = new Urabe($kanojo);
$fields = $connector->get_table_definition("USERS");

## Selecting data
Urabe class returns a query result object, when calling the select method, a Query result object is composed by the following properties:
* result - Saves on an array the query selected data
* query_result - A Boolean flag that indicates if the query was successful.
* query - The SQL statement as a string.
* error - An error message that occurred during the query execution.

The Urabe select method, has to optional parameters:
* row parser - Defined how the data is stored in the result property of the QueryResult class
* encode - A flag that when is enabled instead of returning a QueryResult object a JSON string is returned defined as follow.
{
  "result": [],
  "query_result": <bool>,
  "query": <SQL Statement as String>,
  "error": <null or string message>
}
Example: Selecting all users from USERS table using a Mysterious Parser. Lets say the table has two users.
The Mysterious Parser definition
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
The encoded query result
{
  "result": [{"ID":1,"U_NAME":"Michael"},{"ID":2,"U_NAME":"Jhon"}],
  "query_result": true,
  "query": "SELECT * FROM USER",
  "error": null
}
Now if you select without a parser the data stored in result is saved with the return value taken directly from the function oci_fetch_all. An array inside an array.
The same query as above but with different result.
{
  "result": {
    "ID":[1,2],
    "NAME":["Mike","Jhon"]
  },
  "query_result": true,
  "query": "SELECT * FROM USER",
  "error": null
}