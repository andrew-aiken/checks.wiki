# VNC Check

This check attempts to connect to a VNC server

---

When `MatchHostname` is set compare the VNCs desktop name.

## Parameters

| Parameter     | Description                               | Default  |
| :------------ | ----------------------------------------- | :------: |
| Host          | IP or hostname of the host to run against | REQUIRED |
| Port          | VNC port                                  |   5900   |
| Password      | vnc sessions password                     |          |
| MatchHostname | Check whether the hostname matches        |          |
