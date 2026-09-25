# Redis Check

This check attempts to connect to a Redis server.

---

Values for `Command`:

- "GET": Retrieves a keys value
- "SET": Set the value for a key
- "INCR": Increment the key (must be int)
- "": Does not alter values, just validates authentication

## Parameters

| Parameter     | Description                                                        | Default  |
| :------------ | ------------------------------------------------------------------ | :------: |
| Host          | IP or FQDN of the redis server                                     | REQUIRED |
| Port          | TCP port number the server is listening on                         |   6379   |
| Username      | User that connects to redis                                        |          |
| Password      | Users password                                                     |          |
| Database      | Database to connect to                                             |    0     |
| TLS           | Connect with TLS                                                   |  false   |
| TLSSkipVerify | Whether to skip verification of the server's TLS certificate       |  false   |
| Command       | Redis Command: `GET`, `SET,` `INCR`                                |          |
| Key           | Redis key the command targets                                      |          |
| Value         | Value to set when command is `SET`                                 |          |
| MatchContent  | Whether the value must match a defined regex for the check to pass |  false   |
| ContentRegex  | Regex to match against the keys value                              |   `.*`   |
