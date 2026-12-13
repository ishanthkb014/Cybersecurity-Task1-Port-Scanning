# Task 1: Scan Your Local Network for Open Ports

## Objective
Use Nmap to identify TCP ports reported as open on a device in the local network and understand possible network-service exposure.

## Environment
- Operating system: Windows 11
- Nmap version: 7.993
- Connection: personal phone hotspot
- Laptop IPv4 address: **[REDACTED FOR SAFETY]**
- Subnet mask: **[REDACTED FOR SAFETY]**
- Default gateway: **[REDACTED FOR SAFETY]**
- Scan type: TCP SYN scan (`-sS`)
- Timing template: `-T3`

## Command executed
The target IP address has been redacted in this public submission copy:
```cmd
nmap -sS -T3 [TARGET-IP-REDACTED] -oN scan-results.txt
```

## Results
The scan reported the host as up and identified 9 open TCP ports: 80, 135, 139, 445, 1201, 2103, 2105, 2107, and 6646. It also reported 991 closed TCP ports among the ports scanned by default.

See [`scan-results.txt`](scan-results.txt) for the redacted Nmap output and [`evidence-screenshot.jpg`](evidence-screenshot.jpg) for the redacted screenshot.

## Initial interpretation and security considerations
- `80/tcp (http)`: Nmap associates this port with HTTP. If a web service is not required, stop it; otherwise keep it updated and restrict access.
- `135/tcp (msrpc)`: Windows RPC service mapping. Restrict exposure with Windows Defender Firewall.
- `139/tcp (netbios-ssn)` and `445/tcp (microsoft-ds)`: NetBIOS/SMB-related services. Disable file and printer sharing when unnecessary, use strong authentication, keep Windows updated, and block inbound access on untrusted/public networks.
- `1201/tcp`, `2103/tcp`, `2105/tcp`, and `2107/tcp`: Nmap service-name associations, not proof of the exact application or process. Identify the owning process before deciding whether they are required.
- `6646/tcp (unknown)`: The service was not identified by Nmap. Investigate the listening process before allowing access.

An open port is not automatically a vulnerability. Risk depends on the service, configuration, patch level, authentication, and who can reach it.

## Scope limitation
The evidence documents a scan of **one host**, not every device in the local subnet. This report therefore records a host-level reconnaissance result and does not claim that the entire subnet was scanned. The target IP address is intentionally hidden in this public copy.

## Recommended verification / hardening
Run these commands in an elevated Command Prompt to identify listening ports and their process IDs:
```cmd
netstat -ano
tasklist /fi "PID eq <PID>"
```
Replace `<PID>` with the PID shown by `netstat`. Review Windows Defender Firewall inbound rules, disable unneeded services and file sharing, and use the Public network profile on untrusted Wi-Fi/hotspots.

