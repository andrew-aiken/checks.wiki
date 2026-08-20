# SSH Check

## Parameters

| Parameter    | Description                                                           | Default  |
| :----------- | --------------------------------------------------------------------- | :------: |
| Host         | IP or hostname of the host to run the SSH check against               | REQUIRED |
| Username     | User to SSH with                                                      | REQUIRED |
| Password     | User password                                                         |          |
| Port         | User to SSH with                                                      |    22    |
| Command      | Command to run if successfully connected with SSH                     |          |
| Key          | SSH private key                                                       |          |
| MatchContent | Whether the response must match a defined regex for the check to pass |  false   |
| ContentRegex | Regex for the response to match                                       |   `.*`   |
