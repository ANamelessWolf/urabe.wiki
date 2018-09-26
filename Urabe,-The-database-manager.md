# Introduction
This section descries how to use the database manager to execute SQL statements. The class `Urabe` is initialized using a `KanojoX` connector. `Urabe` database manager is oriented to a web service application and most of the functions returns a web service response. The class allows to select, insert, update, delete or execute whatever SQL statement that can be run using the `execute()` function.

## Initializing the database connector
This class is constructed using a `KanojoX` class, previously initialized as described in the KanojoX section this API supports the functionality to ORACLE, MYSQL and PG. Once this class is constructed an access to the database connector is saved in the property `Urabe::connector`.

  public function __construct($connector)