# SIP Check

This check attempts to connect to a SIP VoIP server.

---

`Transport` currently only supports UDP or TCP.

When `Callee` is not empty, attempt to call the extension.

## Parameters

| Parameter | Description                      | Default  |
| :-------- | -------------------------------- | :------: |
| Host      | IP or FQDN of the sip server     | REQUIRED |
| Port      | SIP server port                  |   5060   |
| Transport | Connection transport method      |          |
| Username  | Username extension               |          |
| Password  | Extensions authentication secret |          |
| Callee    | Extension to dial                |          |
