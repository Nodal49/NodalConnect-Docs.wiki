# Database Connections

The **Database Connections** page is used to configure the DB2 databases that NodalConnect can access.

Each executable is assigned to a configured database connection. One connection can also be designated as the default connection.

![NodalConnect Database Connections page](images\database-connections\db-connections-main.png)

The connection marked **Default** is used when an executable does not specify another database connection.


## Create a Database Connection

Select **New Connection** in the upper-right corner of the page.<br>
This will open the `New Connection` window.

![NodalConnect New Connection page](images\database-connections\new-db-connection.png)

Enter the connection information in the fields. Then test the connection.

| Field | Description |
|---|---|
| **Connection Name** | A Unique and human friendly name for the connection. |
| **Host** | Hostname or IP address of the database server. |
| **Port** | The TCP/IP port used by the databse service. |
| **Database Name** | The Database name or alias. |
| **Schema** | The default Schema to be used by the connection. |
| **Username** | The database account used by NodalConnect. |
| **Password** | The Password for the account. |
| **Active** | Enables the connection to be used by Executables. |
| **Set as Default Connection** | This connection will be used bt Executable that do not specify another connection. |
| **Test Connection** | NodalConnect will test connection with the provide credentials. |

> [!IMPORTANT]
> The Database user account must have permission to connect to the database and execute any stored procedures or SQL statements required by NodalConnect.

## Test Connection

Select **Test** beside the connection you want to verify.

NodalConnect will attempt to open a connection to the configured

> [!NOTE]
> The first connection test may take longer while NodalConnect initializes the database connection pool. Subsequent tests will normally complete more quickly.

When a connection test fails:

1. Select **Edit**.
2. Confirm the host, port, database, schema, and username.
3. Re-enter the database password.
4. Save the connection.
5. Run the test again.

## Security Recommendations

- Use a dedicated database service account for NodalConnect.
- Grant only the permissions required by the configured executables.
- Do not share database passwords through email or support screenshots.
- Update the stored password whenever the database account password changes.