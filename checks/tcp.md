# TCP Check

## Parameters

| Parameter    | Description                                                             | Default  |
| :----------- | ----------------------------------------------------------------------- | :------: |
| Host         | IP or hostname of the host to run the TCP check against                 | REQUIRED |
| Port         | TCP port number to connect to                                           | REQUIRED |
| MatchContent | Whether the connection must match a defined regex for the check to pass |  false   |
| ContentRegex | Regex to match against the connections results                          |   `.*`   |
| Write        | Message to write to the TCP connection                                  |          |
