Enterprise Architect supports various databases. The SQL scripts for initializing the databases can be found on a [separate page](http://www.sparxsystems.com/resources/corporate/index.html#sql_scripts).

## MySQL

We encountered an error initializing a MySQL 5.7.12 server because the default value for DATETIME attributes is `0000-00-00 00:00:00` in the intialization script. The internal representation of dates starts, however, in 1970. Therefore, you have to replace all occurrences of this default value with `1970-01-01 00:00:00`.