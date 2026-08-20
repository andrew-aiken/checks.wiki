# SMTP Check

This check sends an email to a mail server.

---

## Parameter

| Parameter      | Description                                     | Default  |
| :------------- | ----------------------------------------------- | :------: |
| Host           | IP or hostname of the host to send the email to | REQUIRED |
| Sender         | Sender email address                            | REQUIRED |
| Recipient      | Recipient email address                         | REQUIRED |
| Port           | TCP port number to connect to                   |    25    |
| Username       | User that is sending the email                  |          |
| Password       | The users password                              |          |
| Subject        | Subject of the email                            | Subject  |
| Body           | Body of the email                               |   Body   |
| Encrypted      | If the connection should be encrypted           |  false   |
| SkipVerifyCert | Whether to verify the server's TLS certificate  |  false   |
