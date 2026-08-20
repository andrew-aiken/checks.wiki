# SMB Check

This check attempts to connect to a file share.

---

If `File` is specified attempt to retrieve it from the server.
`MatchContent` and `MatchContentHash` will compare against the files contents.

## Parameters

| Parameter        | Description                                         | Default  |
| :--------------- | --------------------------------------------------- | :------: |
| Host             | IP or hostname of the host to run against           | REQUIRED |
| Share            | Name of the SMB share                               | REQUIRED |
| File             | File to retrieve                                    |          |
| Domain           | SMB share domain                                    |          |
| Port             | SMB port                                            |   445    |
| Username         | User to authenticate with                           |          |
| Password         | User's password                                     |          |
| MatchContent     | Whether to match the files contents againsta regex  |  fa;se   |
| ContentRegex     | Regex to match againsts the files contents          |   `.*`   |
| MatchContentHash | Whether or not to match a hash of the file contents |  false   |
| Hash             | The sha3-256 hash digest of the files text          |          |
