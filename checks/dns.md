# DNS Check

## Parameters

| Parameter      | Description                                    | Default  |       JSON       |
| :------------- | ---------------------------------------------- | :------: | :--------------: |
| Server         | The IP of the DNS server to query              | REQUIRED |     `server`     |
| Fqdn           | The FQDN of the host you are looking up        | REQUIRED |      `fqdn`      |
| ExpectedResult | The expected IP of the host you are looking up | REQUIRED | `expectedResult` |
| Port           | The port of the DNS server                     |    53    |      `port`      |
| RecordType     | The type of DNS record to query                |    A     |   `recordType`   |
