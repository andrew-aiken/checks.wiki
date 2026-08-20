# DNS Check

The check performs a DNS lookup of a record and compares it against an expected result.

## Parameters

| Parameter      | Description                           | Default  |
| :------------- | ------------------------------------- | :------: |
| Server         | The IP of the DNS server to query     | REQUIRED |
| Domain         | The FQDN of the host being looking up | REQUIRED |
| ExpectedResult | The expected response data            | REQUIRED |
| Port           | The port of the DNS server            |    53    |
| RecordType     | The type of DNS record to query       |    A     |
