# WinRM Check

This check attempts to connect to a Windows server and run a command on it.

---

The authentication `TransportProtocol` can be either **ntlm** or **kerberos**.
When `Hostname` and `Realm` are needed when connecting over kerberos.

When `Command` is specified attempt to run it against the host.
`MatchContent` compares the commands results againsts the `ContentRegex`.

## Parameters

| Parameter         | Description                                                                | Default  |
| :---------------- | -------------------------------------------------------------------------- | :------: |
| Host              | IP or hostname of the ldap host                                            | REQUIRED |
| Username          | User being logged into                                                     | REQUIRED |
| Password          | The users password                                                         | REQUIRED |
| Port              | TCP port number to connect to                                              |   5985   |
| Command           | Command to run against the target host                                     |  whoami  |
| TransportProtocol | Method of authentication                                                   |   ntlm   |
| Encrypted         | If the connection should be encrypted                                      |  false   |
| Insecure          | Allow the connection to go over insecure connections                       |  false   |
| MatchContent      | Whether the response body must match a defined regex for the check to pass |          |
| ContentRegex      | Regex for the response body to match                                       |   `.*`   |
| Hostname          | Hostname, used when connecting with kerberos                               |          |
| Realm             | Realm, used when connecting with kerberos                                  |          |
