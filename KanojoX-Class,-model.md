# Database model mapper

The connector implements the functionality to select automatically the table definition, implementing the driver definition. The following methods are used internally, defined in each `KanojoX` connection driver.

## get_table_definition_query()

Gets the selection query for selecting the table definition

| Access | Var | Data type | Description |
| -------- | ---- | ----------- |--------|
| public | **$table_name** | _string_ | The table name. |

```php
string public function get_table_definition_query($table_name);
```

**Example:** For example the return selection query for the table `users` in ORACLE is

```sql
SELECT 'COLUMN_ID', 'COLUMN_NAME', 'DATA_TYPE', 
'CHAR_LENGTH', 'DATA_PRECISION', 'DATA_SCALE' 
FROM ALL_TAB_COLS 
WHERE TABLE_NAME = 'users' AND OWNER = 'public'
```

**return:** The selection query

## get_table_definition_parser()

Gets the table definition parser for the database connector, the column names are mapped and the mapped column names are defined in `Warai.php`.

| Access | Var | Data type | Description |
| -------- | ---- | ----------- |--------|
| public | **NONE** | ----------- | -----------  |

```php
FieldDefinition[] public function get_table_definition_parser();
```
**return:** The array of field definition

A similar encoded output 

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

## get_table_definition_mapper()

Gets the table definition mapper for the database connector and returns an associative array.


| Access | Var | Data type | Description |
| -------- | ---- | ----------- |--------|
| public | **NONE** | ----------- | -----------  |

```php
string[] public function get_table_definition_mapper()
```

**Example:** Default column mapping for `ORACLEKanojoX` class.

```php
$map  =  array(
	ORACLE_FIELD_COL_ORDER  =>  TAB_DEF_INDEX,
	ORACLE_FIELD_COL_NAME  =>  TAB_DEF_NAME,
	ORACLE_FIELD_DATA_TP  =>  TAB_DEF_TYPE,
	ORACLE_FIELD_CHAR_LENGTH  =>  TAB_DEF_CHAR_LENGTH,
	ORACLE_FIELD_NUM_PRECISION  =>  TAB_DEF_NUM_PRECISION,
	ORACLE_FIELD_NUM_SCALE  =>  TAB_DEF_NUM_SCALE
);
return  $map;
```
