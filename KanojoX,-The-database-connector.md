# Introduction

`KanojoX` acts as **Urabe** core, it wraps most common functions of a database and unifies them allowing to work transparently between database without changing our code.

The `KanojoX` class is an abstract class must be inherit by each supported driver, currently the application has compatibility with **ORACLE**, **PG** and **MYSQL**. The connector is composed by a group of connection variables, a module with database basic functionality, a result parser, a database model mapper and an error handler.

## Connection variables

To create a connection each `KanojoX` driver implements a different connection method, that uses all or some of the following variables.

| Access | Var | Data type | Description |
| -------- | ---- | ----------- |--------|
| public | **$host** | _string_ | Can be either a host name or an IP address |
| public | **$port** | _int _ | The connection port |
| public | **$db_name** | _string_ | The database name |
| public | **$user_name** | _string_ | The connection user name |
| public | **$password** | _string_ | The connection password |


This variables can be initialize calling the `KanojoX::init` method. This method received a decoded JSON object

```php
void public function init($body_json);
```

### init() function description:

| Name | Data type | Description |
| - | - | - |
| **`$body_json`** | **object** | The request body as decoded JSON object |

**Warnings:** An Exception is thrown if `$body_json` parameter is null
**returns:** _void_

## Content

The content of the class is divided in the following links click any topic for details.

1. [Database basic functionality](https://github.com/ANamelessWolf/urabe/wiki/KanojoX-Class,-database-functionality)
2. [Result parser](https://github.com/ANamelessWolf/urabe/wiki/KanojoX-Class,-result-parser)
3. [Database model mapper](https://github.com/ANamelessWolf/urabe/wiki/KanojoX-Class,-model)
4. [Error and Exception Handling](https://github.com/ANamelessWolf/urabe/wiki/KanojoX-Class,-error-and-exeception-handling)
