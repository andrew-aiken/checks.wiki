# HTTP Check

The check makes a HTTP call to an endpoint.

---

If the request is make with `HTTPS` the `Port` must also align with the change.

The [method](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods) of the request can be set with `Method`.
`Headers` and a `Body` can be added to the request.

When `MatchCode` is specified the response from the server is compared against the `Code` parameter.

When the parameter `Redirects` is set to true the request will follow redirects (301), this can redirect to using HTTPS or another page.

## Parameters

| Parameter    | Description                                                                | Default  |
| :----------- | -------------------------------------------------------------------------- | :------: |
| Host         | IP or FQDN of the HTTP server                                              | REQUIRED |
| Path         | Path to request                                                            |   `/`    |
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
