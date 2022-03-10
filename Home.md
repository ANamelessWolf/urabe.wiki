# Welcome to the urabe-db-manager wiki!

## Application Constants and messages

All application error messages can be configured on the file [Warai.php](https://github.com/ANamelessWolf/urabe-oracle/blob/master/Warai.php). The file is composed by the following sections:

* **Errors** - Defines the error messages thrown by the application
* **Captions** - Defines the caption or reserve words used by the application.
* **Json nodes** - The name of the json nodes that uses the application when returning or reading a value from a json object.
* **Url parameter keys** - The name of the paramaters keys or words that are parse from the url.
* **Function names** - The name of the functions that are passed as a callback.
### Personalizing default messages
It is recommended only change the Errors section, if the constant has % symbol it means it is used as a string format and must has % symbol to avoid string format exceptions.


## Oracle Call Interface (OCI) — Installation and configuration
This is a quick guide to install OCI in windows. These library is need to access Oracle Database `12c`,`11g`,`10g`,`9i` and `8i`. 

### Download Oracle Instant Client [[1](http://www.oracle.com/technetwork/articles/technote-php-instant-084410.html)]:

Preferably 32 bit, 32 bit will also work on 64 bit machines. The client can be downloaded from here [x32](http://www.oracle.com/technetwork/topics/winsoft-085727.html), [x64](https://www.oracle.com/mx/database/technologies/instant-client/winx64-64-downloads.html).

Use version that matches the installed oci8, example use version 11 of the client if you have `extension=php_oci8_11.g.dll` otherwise it won't work with version 12. 

For this configuration we have an `Oracle Database 12c`, and `PHP 5.2.0` that uses `php_oci8_12c.dll` so the download will be:

**Instant Client Package** - Basic: All files required to run **`OCI`**,`OCCI`, and `JDBC-OCI` applications (**`instantclient-basic-nt-12.2.0.1.0`**)

Unzip the package into a location such as `C:\oracle\instantclient_12_2`.

Finally modify the System's PATH Environment Variable with end location, under system variables not user variables

Edit the Windows PATH environment setting and add `C:\oracle\instantclient_12_2`. 

Then you need to restart the System for PATH changes to fully propagate.

Set desired Oracle globalization language environment variables such as `NLS_LANG`. If nothing is set, a default local environment will be assumed. See the Globalization chapter in [The Underground PHP and Oracle Manual](http://www.oracle.com/technetwork/topics/php/underground-php-oracle-manual-098250.html) for more details.

Unset Oracle variables such as `ORACLE_HOME` and `ORACLE_SID`, which are unnecessary with Instant Client.

If you have other Oracle software on the computer then instead of modifying the Windows environment, write a script that sets these values and starts Apache. Otherwise library symbol clashes are likely because of version differences.

Then you need to restart the System for PATH changes to fully propagate.

**Note.**

If you just restart `Apache` without rebooting the system, the Client's DLL files (i.e. `OCL.dll`) will not be loaded (nor found) by PHP's `php_oci8_12c.dll` extension.

### Updating PHP.ini

Now you need to enable the below extensions in PHP , update the `php.ini`
Extension might be different depending on Oracle database version installed.

```ini
;extension=php_oci8.dll
;extension=php_oci8_11.g.dll
;extension=php_oci8_12c.dll
```

Just remove the `;` to uncomment

```ini
extension=php_oci8.dll
extension=php_oci8_11.g.dll
extension=php_oci8_12c.dll
```

## References
[1] [Enabling the PHP OCI8 Extension on Windows](http://www.oracle.com/technetwork/articles/technote-php-instant-084410.html)