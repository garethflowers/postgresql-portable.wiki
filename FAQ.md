## Changing Port Numbers

To change the port number of PostgreSQL Portable you will need to edit two files:
* _**.\PostgreSQLPortable\App\AppInfo\Launcher\PostgreSQLPortable.ini**_  
  Within the `[Environment]` section add (or amend) a PGPORT entry for the desired port number:
  
  i.e. `PGPORT=6543`

* _**.\PostgreSQLPortable\Data\data\postgresql.conf**_
  Within the `CONNECTIONS AND AUTHENTICATION` section uncommend the `port` setting and change its value to the desired port number:

  `port=6543`

Once completed relaunch your PostgreSQL Portable application and you should be connected on the new port number.