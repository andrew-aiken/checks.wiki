# HTTP Check

## Parameters

| Parameter    | Description                                                                | Default  |
| :----------- | -------------------------------------------------------------------------- | :------: |
| Host         | IP or FQDN of the HTTP server                                              | REQUIRED |
| Path         | Path to request - see RFC3986, section 3.3                                 |   `/`    |
| HTTPS        | If HTTPS is to be used                                                     |  false   |
| Port         | TCP port number the HTTP server is listening on                            |    80    |
| Method       | HTTP method to use                                                         |   GET    |
| MatchCode    | Whether the response code must match a defined value for the check to pass |  false   |
| Code         | The response status code to match                                          |   200    |
| MatchContent | Whether the response body must match a defined regex for the check to pass |  false   |
| ContentRegex | Regex for the response body to match                                       |   `.*`   |
| Headers      | Name-value pairs of header fields to add/override                          |          |
| Body         | The request body                                                           |          |
| Redirect     | Whether to follow http redirects                                           |  false   |
| VerifyCert   | Whether to verify the server's TLS certificate                             |  false   |
