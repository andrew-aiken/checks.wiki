# TCP Check

This check performs a simple TCP network connection against a remote server.

---

When `Write` is specified send its value to the server.

`MatchContent` compares the response against the `ContentRegex`.

## Parameters

| Parameter    | Description                                                             | Default  |
| :----------- | ----------------------------------------------------------------------- | :------: |
| Host         | IP or hostname of the host to run the TCP check against                 | REQUIRED |
| Port         | TCP port number to connect to                                           | REQUIRED |
| Write        | Message to write to the TCP connection                                  |          |
| MatchContent | Whether the connection must match a defined regex for the check to pass |  false   |
| ContentRegex | Regex to match against the connections results                          |   `.*`   |
