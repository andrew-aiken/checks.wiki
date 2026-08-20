# Kubernetes Check

This check attempts to connect to a Kubernetes clusters API server.

---

Four methods of authentication are supported:
- None (no auth)
- `Username` & `Password`
- `Token` (bearer)
- Certificate based (`KeyBase64` & `CertBase64`)

When `MatchMinorVersion` is set compare the minor version of the cluster against its value.

The `Query` parameter can be set to perform addition simple list API actions.
Currently only the following queries are supported:

- namespace
- pod

## Parameters

| Parameter         | Description                                | Default  |
| :---------------- | ------------------------------------------ | :------: |
| Host              | IP or hostname of the kubernetes apiserver | REQUIRED |
| Port              | Kubernetes apiserver port                  |   6443   |
| Username          | User to authenticate with                  |          |
| Password          | Users password                             |          |
| Token             | Token for bearer authentication            |          |
| TLSSkipVerify     | Skip validation of the servers certificate |  false   |
| CABase64          | Base64 encoded server certificate          |          |
| KeyBase64         | Base64 encoded client key                  |          |
| CertBase64        | Base64 encoded client certificate          |          |
| MatchMinorVersion | Just the minor version of the apiserver    |          |
| Query             | Additional simple check against an API     |          |
