# Welcome to the urabe-oracle wiki!
## Installation
### Updating PHP.ini
First you need to enable the below extensions in your `php.ini`
Enables the extension depending on the Oracle database version installed.
**;extension=php_oci8.dll**
**;extension=php_oci8_11.g.dll**
**;extension=php_oci8_12c.dll**

Just remove the ";" so that the results will be:

**extension=php_oci8.dll**
**extension=php_oci8_11.g.dll**
**extension=php_oci8_12c.dll**
### Download Oracle Instant Client [[1]](http://www.oracle.com/technetwork/articles/technote-php-instant-084410.html):

Preferably 32 bit, 32 bit will also work on 64 bit machines. The client can be downloaded from [here](http://www.oracle.com/technetwork/topics/winsoft-085727.html).

Use version that matches the installed oci8, example use version 11 of the client if you have **extension=php_oci8_11.g.dll** otherwise it won't work with version 12. 

For this configuration we have an **Oracle Database 12c**, and **PHP 5.2.0** that uses **php_oci8_12c.dll**
the download will be:

Instant Client Package - Basic: All files required to run **OCI**, OCCI, and JDBC-OCI applications (**instantclient-basic-nt-12.2.0.1.0**)

Unzip the package into a location such as **C:\oracle\instantclient_12_2**.

Finally modify the System's PATH Environment Variable with end location, under system variables not user variables

Edit the Windows PATH environment setting and add **C:\oracle\instantclient_12_2**. 

Commonly you need to reboot Windows so the new environment is correctly set.

Set desired Oracle globalization language environment variables such as NLS_LANG. If nothing is set, a default local environment will be assumed. See the Globalization chapter in [The Underground PHP and Oracle Manual](http://www.oracle.com/technetwork/topics/php/underground-php-oracle-manual-098250.html) for more details.

Unset Oracle variables such as _ORACLE_HOME_ and _ORACLE_SID_, which are unnecessary with Instant Client.

If you have other Oracle software on the computer then instead of modifying the Windows environment, write a script that sets these values and starts Apache. Otherwise library symbol clashes are likely because of version differences.

Then you need to restart the System for PATH changes to fully propagate.

**Note.**

If you just restart XAMPP/WAMP without restarting the machine the Client's DLL files (i.e. OCL.dll) will not be loaded (nor found) by PHP's php_oci8_12c.dll extension.
## Application Constants and messages
All application error messages can be configured on the file [Warai.php](https://github.com/ANamelessWolf/urabe-oracle/blob/master/Warai.php). The file is composed by the following sections:
* **Errors** - Defines the error messages thrown by the application
* **Captions** - Defines the caption or reserve words used by the application.
* **Json nodes** - The name of the json nodes that uses the application when returning or reading a value from a json object.
* **Url parameter keys** - The name of the paramaters keys or words that are parse from the url.
* **Function names** - The name of the functions that are passed as a callback.
### Personalizing default messages
It is recommended only change the Errors section, if the constant has % symbol it means it is used as a string format and must has % symbol to avoid string format exceptions.
## References
[1] [Enabling the PHP OCI8 Extension on Windows](http://www.oracle.com/technetwork/articles/technote-php-instant-084410.html)