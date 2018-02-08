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
$connector->close();
```
## Closing the database
To close the database after running all queries, Urabe must call the method close.
```
void close();
```
## Selecting data
The Urabe class implements a group of SQL Statements that returns a `QueryResult` object. The query result object is composed by the following properties:
* **result** - The selected data saved as an array.
* **query_result** - A Boolean flag that indicates if the query was successful.
* **query** - The SQL query as a string.
* **error** - An error message that occurred during the query execution.

The Urabe select method, has to optional parameters:
```
QueryResult|string select(string $query, MysteriousParser $parser = null, $bool $encode = true)
```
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
**Example**: 

**Users table definition**

![USERS Table](https://github.com/ANamelessWolf/urabe-oracle/blob/master/testing/img/user_table.PNG)

**Users table content**

![USERS Table Content](https://github.com/ANamelessWolf/urabe-oracle/blob/master/testing/img/user_table_data.PNG)

Let select all users from the table USERS using a Mysterious Parser, for this example _Lets say the table has only two users_.

**The parser definition**
```
{
  "fields": [
    {
      "field_name": "ID",
      "data_type": "INTEGER"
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
Now selecting without a parser the data will be stored as the default return value of the function [oci_fetch_all()](http://php.net/manual/en/function.oci-fetch-all.php). The function _oci_fetch_all_ returns the result as a double array. The first array uses the column name as index, the second array uses a number index.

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
### Selecting All data from a table.
Urabe implements another method called _select_all_ 
```
QueryResult|string select_all(string $table_name, MysteriousParser $parser = null, bool $encode )
```
This method simplifies the Urabe _select_ method, allowing to receive a table name instead of a SQL query to construct the following query.
```
SELECT * FROM <table_name>
```
Once the table name is received the _select_all_ method calls the _select_ method using the constructed query as initial parameter.

**Example**: To select all users
```
$kanojo = new KanojoX();
$connector = new Urabe($kanojo);
$result = $connector->select_all("USERS");
$connector->close();
```

### Other selection modes
The following methods don't need a parser and are used when information of one column is needed.
#### Selecting the first value from one column
You can select the first value from the first selected column using the Urabe method _select_one_, this method has one optional parameter that returns a default value when no results can be retrieve by the query.
```
string select_one(string $query, string $default_val = "")
```
**Example**: To select the first found user name
```
$kanojo = new KanojoX();
$connector = new Urabe($kanojo);
$query = "SELECT U_NAME FROM USERS";
$result = $connector->select_one("$query","Empty");
$connector->close();
echo $result;
```

**The printed result will be**
```
Mike
```
**If the table had not had any users the printed result will be**
```
Empty
```
#### Selecting all values stored from one column
You can select all values from the first selected column using the Urabe method _select_items_. The result value is retrieve directly from the fetch.
```
mixed[] select_items(string $query)
```
**Example**: To select all user names
```
$kanojo = new KanojoX();
$connector = new Urabe($kanojo);
$query = "SELECT U_NAME FROM USERS";
$result = $connector->select_one("$query","Empty");
$connector->close();
```
**The result content will be**
```
array(3)=>{"Mike", "Jhon", "Angela"}
```
#### Selecting the schema table names
To select all table names Urabe has the method _select_table_names_ that retrieves the database table names on an array of strings.
```
string[] select_table_names();
```