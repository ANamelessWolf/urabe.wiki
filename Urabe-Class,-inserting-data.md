## Inserting data into the database

For the following examples, we'll continue using the table named _USERS_:

![User table](https://raw.githubusercontent.com/ANamelessWolf/urabe/master/testing/img/user_table.PNG)
`Urabe` has two main methods to simplify the data insertion, one execute a simple insert an the other multiple insert in one query.

## Inserting one record

To add one record to a table using the `Urabe` instead of using a SQL Statement, you could call the function only two arrays, the first array must be the list to define which fields to put the data in, and the second array must contain the data itself.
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
$connector->close();
```
*The printed result will be*
```
{
  "result": [],
  "query_result": true,
  "query": "INSERT INTO USERS("U_NAME", "U_PASS") VALUES ('Jen', '2018abc')",
  "error": null
}
```
## Inserting more than one record
To insert more than one record you can use `insert_bulk` method that receives the table name, an array that define the list of field names to put the data in, and the records as a double array, each record size must match the field array size. This function also has an optional parameter that defines the type of output, the result is returned as a QueryResult object or as encoded JSON string.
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
$connector->close();
```
*The printed result will be*
```
{
  "result": [],
  "query_result": true,
  "query": "INSERT INTO USERS(U_NAME,U_PASS) SELECT 'Jen','2349hg' FROM DUAL UNION ALL SELECT 'Jack','2018abc' FROM  DUAL",
  "error": null
}
```