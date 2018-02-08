# Introduction
This section will teach how to insert, update, and delete records from a table using the Urabe class.
For the following examples will be using a table named USERS defined as follows:

![USERS Table](https://github.com/ANamelessWolf/urabe-oracle/blob/master/testing/img/user_table.PNG)

# Inserting Records into a Table
## Inserting one record
To add one record to a table using the Urabe class you don't need to use a SQL Statement only two arrays, the first array must be the list to define which fields to put the data in, and the second array must contain the data itself.
And optional parameter is given to define the output, the result is returned as a QueryResult object or as encoded JSON string.
The Urabe insert method 
```
QueryResult|String insert(string $table_name, string[] $fields, mixed[] $values, bool $encode = true)
```
**Example**: Inserting a new user to the table.
```
$kanojo = new KanojoX();
$connector = new Urabe($kanojo);
$fields_def = array("U_NAME", "U_PASS");
$fields_data = array("Jen", "2018abc");
$result = $connector->insert("USERS", $fields_def, $fields_data);
echo $result;
```
*The printed result will be*
{
  "result": [],
  "query_result": true,
  "query": "INSERT INTO USERS("U_NAME", "U_PASS") VALUES ('Jen', '2018abc')",
  "error": null
}
```
## Inserting one record
To insert more than one record you can use `insert_bulk` method that receives the table name, an array that define the list of field names to put the data in, and the records as a double array, each array must match the field array size. This function also has an optional parameter that defines the type of output, the result is returned as a QueryResult object or as encoded JSON string.
The Urabe insert_bulk method 
```
QueryResult|String insert_bulk(string $table_name, string[] $fields, mixed[][] $values, bool $encode = true)
```
**Example**: Inserting two users to the table.
```
$kanojo = new KanojoX();
$connector = new Urabe($kanojo);
$fields_def = array("U_NAME", "U_PASS");
$fields_data = array(array("Jen", "2018abc"), array("Jack", "2349hg"));
$result = $connector->insert_bulk("USERS", $fields_def, $fields_data);
echo $result;
```
*The printed result will be*
{
  "result": [],
  "query_result": true,
  "query": "INSERT INTO USERS(U_NAME,U_PASS) SELECT 'Jen','2349hg' FROM DUAL UNION ALL SELECT 'Jack','2018abc' FROM  DUAL",
  "error": null
}
```
# Updating Records in a Table
# Deleting Records from a Table