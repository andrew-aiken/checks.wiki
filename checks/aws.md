# AWS Check

This check calls AWS to validate credentials against an STS call

## Parameters

| Parameter       | Description               | Default  |
| :-------------- | ------------------------- | :------: |
| AccessKey       | AWS access key            | REQUIRED |
| SecretAccesskey | AWS secret access key     | REQUIRED |
| Account         | The expected account id   |          |
| Endpoint        | Override the STS endpoint |          |
