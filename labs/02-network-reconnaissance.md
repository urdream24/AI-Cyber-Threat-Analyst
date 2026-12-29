# Lab 02 — Network reconnaissance

## 1. Objective

Perform a controlled initial TCP port and service-discovery assessment of the authorised Windows 11 lab client from Kali Linux, then interpret and document the observed results.

## 2. Scope

- **Source:** Kali Linux lab VM.
- **Target:** Windows 11 lab client only.
- **Network:** VMware Host-only lab network.
- **Authorisation:** User-owned virtual lab systems only.
- **Out of scope:** Physical LAN, public IP addresses, and any unrelated host.

## 3. Prerequisites

- [x] Kali Linux and Windows 11 lab VMs prepared.
- [x] Host-only network configured by the lab owner.
- [x] Kali-to-Windows ICMP connectivity confirmed.
- [x] Nmap version 7.98 verified on Kali.
- [x] Target address recorded in the lab inventory.

## 4. Initial TCP port and service discovery

Run from Kali against the Windows 11 lab client's verified address:

```bash
sudo nmap -sS -sV -T3 <WINDOWS_LAB_IP> -oN lab02-scan.txt
```

Option meanings:
- `sudo`: runs Nmap with the privileges required for a TCP SYN scan.
- `-sS`: performs a TCP SYN scan to determine the state of TCP ports.
- `-sV`: probes discovered open ports to identify services and, where possible, their versions.
- `-T3`: uses Nmap's normal timing template.
- `<WINDOWS_LAB_IP>`: the authorised Windows 11 lab client only.
- `-oN lab02-scan.txt`: saves the scan output in normal text format to a local file.

By default, Nmap checks its 1,000 most common TCP ports. This command is not a scan of every TCP port.

## 5. Results

Pending execution. Record the scan date, host state, open ports, detected services, and relevant version information here. Do not invent or infer results.

## 6. Analysis

For each discovered service:
- Explain its purpose.
- Determine whether it is expected on the Windows lab client.
- Note any version or exposure concerns supported by the scan.
- Distinguish confirmed observations from hypotheses.
- Do not treat a service banner alone as proof of a vulnerability.

## 7. Evidence and privacy

Keep the original output locally. Before publishing evidence in this public repository, redact private IP addresses, hostnames, MAC addresses, usernames, and any other identifying details.

## 8. Completion criteria

- [ ] Scan completed against the authorised Windows lab client only.
- [ ] Output reviewed and interpreted.
- [ ] Findings and limitations documented.
- [ ] Sanitised evidence added, if appropriate.

**Status:** Prerequisites complete; scan results pending.
