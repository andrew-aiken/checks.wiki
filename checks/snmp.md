# SNMP Check

This check connects to an application serving SNMP and retrieves one of its metrics.

---

All three SNMP `Version` are supported: 1, 2c, 3.

Version 2c supported authentication with a `CommunityString`.

Version 3 authentication usese `Username`, `AuthPassphrase` and `PrivacyPassphrase`.

`MatchContent` compares the response value againsts the `ContentRegex`.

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
