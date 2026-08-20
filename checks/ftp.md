# FTP Check

The check attempts to login to a FTP server.

---

If the `File` parameter is set attempt to retrieve the specific file and compare its contents against optional regex or hash.

## Parameters

| Parameter        | Description                                                                           | Default  |
| :--------------- | ------------------------------------------------------------------------------------- | :------: |
| Host             | IP or FQDN of the FTP server                                                          | REQUIRED |
| Username         | User that connects to the FTP server                                                  | REQUIRED |
| Port             | TCP port number the FTP server is listening on                                        |    21    |
| Password         | The users password                                                                    |          |
| TLS              | Whether to secure the control and data connections with explicit TLS (FTPS, AUTH TLS) |  false   |
| TLSSkipVerify    | Whether to skip verification of the server's TLS certificate                          |  false   |
| File             | File to retrieve from the server                                                      |          |
| MatchContent     | Whether the file must match a defined regex for the check to pass                     |  false   |
| ContentRegex     | Regex to match against the returned file                                              |          |
| MatchContentHash | Whether or not to match a hash of the file contents                                   |  false   |
| Hash             | The sha3-256 hash digest of the files text                                            |          |
