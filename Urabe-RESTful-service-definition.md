# Introduction
This section describes how to create a web service using urabe and HasamiWrapper class.
## [HasamiWrapper](https://github.com/ANamelessWolf/urabe-oracle/blob/master/urabe/HasamiWrapper.php)
This class is designed to create the basic structure of a webservice, the web service is wrapped to database table, and needs a parser `MysteriousParser` to decide wich data is selected and how the data will be selected.
The webservice works making CRUD petitions via a RESTful service using the verbose `GET`, `POST`, `PUT`, `DELETE`. 
To create a new web service the Hasami Wrapper used the following constructor.
```
__construct(string $table_name, KanojoX $connection_id, string $primary_key = null, FieldDefinition[] $table_def = null)
```
#### Constructor parameters 
* **table_name** - The name of the table.
* **connection_id** - The connection id.
* **primary_key** - The table primary key name, this parameter is needed to use the default RESTful actions.
* **table_def** - The array of table definitions are used to create the mysterious parser. If null the table field definitions are selected from the table.

**Example**: Creates a new web service for the table employees, that creates the field definition from a json file.
#### JSON file employee.JSON 
```
{
    "fields": [
      {
        "field_name": "ID",
        "data_type": "LONG"
      },
      {
        "field_name": "NAME",
        "data_type": "VARCHAR"
      },
      {
        "field_name": "JOB",
        "data_type": "VARCHAR"
      },
      {
        "field_name": "SALARY",
        "data_type": "NUMBER"
      }
    ]
}
```
#### Web service construction
```
$kanojo = new KanojoX();
$table_def = open_json_file("employee.JSON");
$table_def = FieldDefinition::parse_result($table_def);
$service = new HasamiWrapper("EMPLOYEE", $kanojo, "ID", $table_def);
``` 
The wrapper also reads the petition body, and extracts the query parameters, via the Get variables or by the URL parameters.

### HasamiWrapper Properties
The web service wrapper