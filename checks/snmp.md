# SNMP Check

## Parameters

| Parameter         | Description                                                             | Default  |
| :---------------- | ----------------------------------------------------------------------- | :------: |
| Host              | IP or hostname of the system                                            | REQUIRED |
| OID               | Object identifier to request                                            | REQUIRED |
| Port              | snmp udp port                                                           |   161    |
| CommunityString   | Community string                                                        |          |
| Username          | Username for SNMPv3 authentication                                      |          |
| AuthPassphrase    | Authentication passphrase for SNMPv3                                    |          |
| PrivacyPassphrase | Privacy passphrase for SNMPv3                                           |          |
| Retries           | Amount of retries for the connection                                    |    1     |
| Version           | SNMP version to connect with                                            |    3     |
| MatchContent      | Whether the connection must match a defined regex for the check to pass |  false   |
| ContentRegex      | Regex to match against the OID query result                             |   `.*`   |
