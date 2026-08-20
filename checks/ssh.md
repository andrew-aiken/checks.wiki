# SSH Check

This check attempts to connect to a server with SSH and run a command on it.

---

Authentication can be done with either `Username` & `Password` or with a private `Key`.

When `Command` is specified attempt to run it against the host.
`MatchContent` compares the commands results againsts the `ContentRegex`.

## Parameters

| Parameter    | Description                                                           | Default  |
| :----------- | --------------------------------------------------------------------- | :------: |
| Host         | IP or hostname of the host to run the SSH check against               | REQUIRED |
| Username     | User to SSH with                                                      | REQUIRED |
| Password     | User password                                                         |          |
| Port         | User to SSH with                                                      |    22    |
| Key          | SSH private key                                                       |          |
| Command      | Command to run if successfully connected with SSH                     |          |
| MatchContent | Whether the response must match a defined regex for the check to pass |  false   |
| ContentRegex | Regex for the response to match                                       |   `.*`   |
