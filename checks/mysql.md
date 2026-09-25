# MySQL Check

This check attempts to connect to a MySQL or MariaDB database server.

---

`Query` is a full SQL command that will be executed once connected to the database.

If `MatchContent` is set compare the result of the `Query` against the `ContentRegex`.

## Parameters

| Parameter    | Description                                                                  | Default  |
| :----------- | ---------------------------------------------------------------------------- | :------: |
| Host         | IP or FQDN of the database server                                            | REQUIRED |
| Username     | User that connects to the mysql database                                     | REQUIRED |
| Database     | Database to connect to                                                       | REQUIRED |
| Port         | TCP port number the mysql server is listening on                             |   3306   |
| Password     | The users password                                                           |          |
| TLS          | TLS connection option                                                        | "false"  |
| Query        | SQL Query to run                                                             |          |
| MatchContent | Whether the queries results must match a defined regex for the check to pass |  false   |
| ContentRegex | Regex to match against the returned contents                                 |   `.*`   |
