# LDAP Check

This check attempts to authenticate to a directory server.

---

If the `Username` field is **not** in a LDIF format (`cn=admin,dc=example,dc=org`), it gets appended with the `Domain` field (`username@domain`).

## Parameters

| Parameter      | Description                                    | Default  |
| :------------- | ---------------------------------------------- | :------: |
| Host           | IP or hostname of the ldap host                | REQUIRED |
| Username       | User to login to                               | REQUIRED |
| Port           | TCP port number to connect to                  |   389    |
| Domain         | Domain of the LDAP server                      |          |
| Password       | The users password                             |          |
| Encrypted      | If the connection should be encrypted          |  false   |
| SkipVerifyCert | Whether to verify the server's TLS certificate |  false   |
