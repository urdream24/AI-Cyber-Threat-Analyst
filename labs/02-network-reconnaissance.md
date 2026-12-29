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

The scan was run from Kali against the authorised Windows 11 lab client:

```bash
sudo nmap -sS -sV -T3 <WINDOWS_LAB_IP> -oA windows-client-scan
```

Option meanings:
- `sudo`: runs Nmap with the privileges required for a TCP SYN scan.
- `-sS`: performs a TCP SYN scan to determine the state of TCP ports.
- `-sV`: probes discovered open ports to identify services and, where possible, their versions.
- `-T3`: uses Nmap's normal timing template.
- `<WINDOWS_LAB_IP>`: the authorised Windows 11 lab client only.
- `-oA windows-client-scan`: saves normal, XML, and grepable output files using the same filename prefix.

By default, Nmap checks its 1,000 most common TCP ports. This command is not a scan of every TCP port.

## 5. Results

**Scan status:** Completed successfully.

- **Nmap version:** 7.98.
- **Host state:** Up.
- **Scan duration:** 12.68 seconds.
- **Ports scanned:** 1,000 common TCP ports.
- **Open ports:** 3.
- **Closed ports:** 997 (reset).
- **Filtered ports:** 0 reported.

### Observed open ports

| Port | State | Nmap service identification |
|---|---|---|
| 135/tcp | Open | msrpc — Microsoft Windows RPC |
| 139/tcp | Open | netbios-ssn — Microsoft Windows NetBIOS |
| 445/tcp | Open | microsoft-ds? — service identification uncertain |

Nmap's service information identified the operating system family as Windows. The MAC address vendor was identified as VMware; the actual MAC address is intentionally not published.

### Initial interpretation

- TCP/135 was identified as Microsoft Windows RPC.
- TCP/139 was identified as Microsoft NetBIOS-SSN.
- TCP/445 was identified as an open port associated with Microsoft-DS, but Nmap did not confidently identify the service details. The question mark in the output indicates uncertainty.
- No specific SMB protocol version was established by this scan.
- An open port indicates that a service is accepting connections; it does not, by itself, prove a vulnerability.

## 6. Analysis and next steps

The initial scan confirms that the Windows lab client exposes three TCP services among the 1,000 common TCP ports tested.

Further controlled enumeration is required before making claims about SMB protocol versions or security configuration. In particular, the current results do not establish whether SMBv1, SMBv2, or SMBv3 is enabled.

For each discovered service:
- Explain its purpose.
- Determine whether it is expected on the Windows lab client.
- Note any version or exposure concerns supported by further evidence.
- Distinguish confirmed observations from hypotheses.
- Do not treat a service banner alone as proof of a vulnerability.

## 7. Evidence and privacy

The original Nmap output files were saved locally using the `windows-client-scan` filename prefix:
- `windows-client-scan.nmap`
- `windows-client-scan.xml`
- `windows-client-scan.gnmap`

Before publishing evidence in this public repository, redact private IP addresses, hostnames, MAC addresses, usernames, and any other identifying details.

## 8. Completion criteria

- [x] Scan completed against the authorised Windows lab client only.
- [x] Output reviewed and initial findings interpreted.
- [x] Findings and limitations documented.
- [ ] Follow-up service enumeration completed.
- [ ] Sanitised evidence added, if appropriate.

**Status:** Initial reconnaissance completed; follow-up service enumeration pending.
