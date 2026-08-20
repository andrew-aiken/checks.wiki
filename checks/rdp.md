# RDP Check

This check attempts to authenticate to a server running RDP.

---

If `Domain` is specified attempt to connect as an AD user.

## Parameters

| Parameter | Description                          | Default  |
| :-------- | ------------------------------------ | :------: |
| Host      | Server host being connected to       | REQUIRED |
| Username  | User connecting to the server        | REQUIRED |
| Password  | Users password                       | REQUIRED |
| Port      | RDP connection port                  |   3389   |
| Domain    | Domain if connecting with an AD user |          |
