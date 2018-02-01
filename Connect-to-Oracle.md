## Connecting to Oracle
In this section the user will see how to connect with oracle.
### Connecting with KanojoX.php
[Kanojo Class](https://github.com/ANamelessWolf/urabe-oracle/blob/master/KanojoX.php) is a wrapper that simplify the creation of a resource connection object of type oci8 connection, this class specifies the following properties:
* **host** - The Oracle database host name or an IP address
* **service_name** - The Oracle database service name
* **user_name** - Oracle user name
* **password** - Oracle user password

You can change Kanojo class default values to connect directly by only using the method `create_connection`.

Example

Initialize a new instance of Kanojo

`$kanojo = new KanojoX();`

Call the `create_connection()` method and saves the result as follows.

`$conn = $kanojo->create_connection();`

By default it connects using the host and service name like this example `//127.0.0.1/pdb_orcl`.

The result creates a resource object specified on the [PHP: oci_connector](http://php.net/manual/en/function.oci-connect.php), after using the connection object, close it calling the method  [oci_close()](http://php.net/manual/en/function.oci-close.php).

See testing [/testing/connection_tester.php](https://github.com/ANamelessWolf/urabe-oracle/blob/master/testing/connection_tester.php) for a complete example.

By default the application use UTF8 charset, to modify this value edit the constant value `DEFAULT_CHAR_SET` on Kanojo.php. For information on charset check [Choosing a Charset](https://docs.oracle.com/cd/B19306_01/server.102/b14225/ch2charset.htm)
