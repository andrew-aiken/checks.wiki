# ICMP Check

The check performs an ICMP ping against a host.

---

`Count` sets the amount of ICMP requests to make.
When `AllowPacketLoss` is set to true compare the amount of successful pings against the allowed minimum `Percent`.
If not set only validate the sent and received are the same.

## Parameters

| Parameter       | Description                                              | Default  |
| :-------------- | -------------------------------------------------------- | :------: |
| Host            | IP or hostname of the host to run the ICMP check against | REQUIRED |
| Count           | The number of ICMP requests to send per check            |    1     |
| AllowPacketLoss | Pass check based on received pings matching Count        |  false   |
| Percent         | Percent of packets needed to come back to pass the check |   100    |
