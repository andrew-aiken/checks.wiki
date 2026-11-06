# Git Check

The check attempts to connect to a remote Git server and clone a repository.

---

Only the `Host` (github.com) and `Path` (/git-fixtures/basic.git) parameters are required for the minimal check.

Authentication methods are provided:

- Username & Password
- Token
- Key

Either **https** or **ssh** `Protocols` connections can be made.
The `Branch` and `Tag` parameters are exclusive to each other.
The `MatchHeadHash` & `HeadHash` will compare the head of the checkout repository against a known commit.

When `File` is specified attempt to retrieve the file from the head of the checked out repository.
The files content can be compared against a regex or hash.

## Parameters

| Parameter        | Description                                                       | Default  |
| :--------------- | ----------------------------------------------------------------- | :------: |
| Host             | IP or FQDN of the git server                                      | REQUIRED |
| Path             | Repository path to append to the host                             | REQUIRED |
| Port             | TCP port number the git server is listening on                    |          |
| Username         | User to authenticate to the git repository                        |          |
| Password         | The users password                                                |          |
| Token            | Token used for authentication                                     |          |
| Protocol         | How to connect to the git server                                  |  https   |
| Branch           | Target branch to checkout                                         |   main   |
| Key              | SSH private key used for authentication                           |          |
| Tag              | Target tag to checkout                                            |          |
| TLSSkipVerify    | Whether to skip verification of the server's TLS certificate      |  false   |
| MatchHeadHash    | Whether or not to compare the head commit hash                    |  false   |
| HeadHash         | The hash digest of the commit                                     |          |
| File             | File to retrieve from the git repository                          |          |
| MatchContent     | Whether the file must match a defined regex for the check to pass |  false   |
| ContentRegex     | Regex to match against the content of the returned file           |   `.*`   |
| MatchContentHash | Whether or not to match a hash of the file contents               |  false   |
| ContentHash      | The sha3-256 hash digest of the files contents                    |          |

## Examples

```json
{
  "host": "github.com",
  "port": 443,
  "path": "andrew-aiken/andrew-aiken.git",
  "protocol": "https",
  "branch": "default"
}
```

```json
{
  "host": "github.com",
  "port": 22,
  "path": "andrew-aiken/andrew-aiken.git",
  "key": "-----BEGIN OPENSSH PRIVATE KEY-----\nAAAAAXXXXXXXXXXXFsAQI=\n-----END OPENSSH PRIVATE KEY-----",
  "protocol": "ssh",
  "branch": "default",
  "file": "README.md",
  "matchContent": true,
  "contentRegex": ".*About.*"
}
```
