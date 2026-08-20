# ICMP Check

## Parameters

| Parameter       | Description                                                                               | Default  |
| :-------------- | ----------------------------------------------------------------------------------------- | :------: |
| Host            | IP or hostname of the host to run the ICMP check against                                  | REQUIRED |
| Count           | The number of ICMP requests to send per check                                             |    1     |
| AllowPacketLoss | Pass check based on received pings matching Count; if false, will use percent packet loss |   true   |
| Percent         | Percent of packets needed to come back to pass the check                                  |   100    |
