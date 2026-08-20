# PostgreSQL Check

## Parameters

| Parameter    | Description                                                       | Default  |
| :----------- | ----------------------------------------------------------------- | :------: |
| Host         | IP or FQDN of the database server                                 | REQUIRED |
| Username     | User that connects to the postgresql database                     | REQUIRED |
| Database     | Database to connect to                                            | REQUIRED |
| Port         | TCP port number the postgresql server is listening on             |   5432   |
| Password     | The users password                                                |          |
| TLS          | TLS connection option                                             | "prefer" |
| Query        | SQL Query to run                                                  |          |
| MatchContent | Whether the file must match a defined regex for the check to pass |  false   |
| ContentRegex | Regex to match against the returned file                          |   `.*`   |
