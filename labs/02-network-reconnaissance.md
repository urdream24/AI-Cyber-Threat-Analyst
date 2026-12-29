# Lab 02 — Network reconnaissance

## 1. Objective

Perform a controlled, initial service-discovery assessment of the authorised Windows 11 lab client from Kali Linux, then interpret and document the observed results.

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
- [ ] Confirm the target address from the current lab inventory before scanning.

## 4. Initial service discovery

Run from Kali, replacing the placeholder with the Windows 11 lab client's verified IP address:

```bash
nmap -sV -T3 <WINDOWS_LAB_IP>
```

Option meanings:
- `-sV`: probe detected open ports to identify the services and, where possible, their versions.
- `-T3`: use Nmap's normal timing profile.
- `<WINDOWS_LAB_IP>`: scan only the authorised Windows 11 lab client.

This is an initial scan of Nmap's default set of commonly used ports; it is not a complete assessment of every TCP port.

## 5. Results

Pending execution. Record the exact command, scan date, host state, open ports, detected services, and relevant version information here. Do not invent or infer results.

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

**Status:** Prepared; scan results pending.
