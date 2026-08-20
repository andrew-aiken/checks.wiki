# IMAP Check

This check attempts to retrieve a message from a users mail server inbox.

---

When `MatchMailCount` is set to a non-zero value will test if the users inbox contains exactly that amount of emails, if not does not pass.

When `MailID` is set to a non-zero value attempt to retrieve the email with that index.
`MatchSubject` and `MatchBody` can be used to compare againsts the returned messages contents.

## Parameters

| Parameter      | Description                                        | Default |
| :------------- | -------------------------------------------------- | :-----: |
| Host           | IP or hostname of the mail server                  | REQUIRE |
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
