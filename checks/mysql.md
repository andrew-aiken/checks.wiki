# MySQL Check

## Parameters

| Parameter    | Description                                                       | Default  |
| :----------- | ----------------------------------------------------------------- | :------: |
| Host         | IP or FQDN of the database server                                 | REQUIRED |
| Username     | User that connects to the mysql database                          | REQUIRED |
| Database     | Database to connect to                                            | REQUIRED |
| Port         | TCP port number the mysql server is listening on                  |   3306   |
| Password     | The users password                                                |          |
| TLS          | TLS connection option                                             | "false"  |
| Query        | SQL Query to run                                                  |          |
| MatchContent | Whether the file must match a defined regex for the check to pass |  false   |
| ContentRegex | Regex to match against the returned file                          |   `.*`   |
