# IMAP Check

## Parameters

| Parameter      | Description                                        | Default |
| :------------- | -------------------------------------------------- | :-----: |
| Host           | IP or hostname of the host to send the mail to     | REQUIRE |
| Username       | User that is sending the mail                      | REQUIRE |
| Inbox          | Inbox of the mail server to connect to             | REQUIRE |
| Port           | TCP port number to connect to                      |   143   |
| Password       | The users password                                 |         |
| Encrypted      | If the connection should be encrypted              |  false  |
| SkipVerifyCert | Whether to verify the server's TLS certificate     |  false  |
| MatchMailCount | Match against the mail count                       |    0    |
| MailID         | Mail id to compare againsts.                       |    0    |
| MatchSubject   | Whether to match the mails subject against a regex |  false  |
| SubjectRegex   | Regex to match againsts the subject                |  `.*`   |
| MatchBody      | Whether to match the mails body against a regex    |  false  |
| BodyRegex      | Regex to match againsts the body                   |  `.*`   |
