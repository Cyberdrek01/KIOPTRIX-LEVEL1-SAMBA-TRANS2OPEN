# Reconnaissance Notes

## Objective
Identify live hosts within the local subnet.

## Method Used
ARP scanning using netdiscover.

## Command Executed

```bash
netdiscover
```
## Findings

Target identified at IP: 10.10.0.3

MAC vendor: PCS Systemtechnik GmbH

Likely VirtualBox guest environment

## Observations

Target machine is within the same host-only network.

No external exposure detected at this stage.

Proceeding to port scanning for service discovery.
