# Git Check

## Parameters

| Parameter        | Description                                                       | Default  |
| :--------------- | ----------------------------------------------------------------- | :------: |
| Host             | IP or FQDN of the git server                                      | REQUIRED |
| Path             | Repository path to append to the host                             | REQUIRED |
| Port             | TCP port number the git server is listening on                    |    22    |
| Username         | User to authenticate to the git repository                        |          |
| Password         | The users password                                                |          |
| Token            | Token used for authentication                                     |          |
| Protocol         | How to connect to the git server                                  |  https   |
| Branch           | Target branch to checkout                                         |   main   |
| Tag              | Target tag to checkout                                            |          |
| TLSSkipVerify    | Whether to skip verification of the server's TLS certificate      |  false   |
| File             | File to retrieve from the git repository                          |          |
| MatchContent     | Whether the file must match a defined regex for the check to pass |  false   |
| ContentRegex     | Regex to match against the content of the returned file           |   `.*`   |
| MatchHeadHash    | Whether or not to compare the head commit hash                    |  false   |
| HeadHash         | The hash digest of the commit                                     |          |
| MatchContentHash | Whether or not to match a hash of the file contents               |  false   |
| ContentHash      | The sha3-256 hash digest of the files contents                    |          |
