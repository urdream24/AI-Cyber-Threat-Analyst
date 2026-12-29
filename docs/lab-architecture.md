# Laboratory Architecture

## 1. Purpose

This document records the intended lab design for AI Cyber Threat Analyst. It is an initial architecture, not proof that every network setting has already been configured.

## 2. Current Environment

- Windows 11 host
- VMware Workstation
- Kali Linux virtual machine
- Git and GitHub for version control

A Windows virtual machine or host may be used as a target only when it is explicitly included in the authorised lab scope.

## 3. Logical Architecture

```text
                 Project workstation
                  Windows 11 host
                        |
                 VMware Workstation
                        |
             Isolated lab virtual network
                  /             \
             Kali Linux      Test target(s)
             Security VM     (authorised only)
                  |
        Reconnaissance and data collection
                  |
          Structured security data
                  |
        Python analysis and validation
                  |
          AI-assisted interpretation
                  |
       Findings, evidence and recommendations
```

The diagram describes the intended logical flow. It does not assert a confirmed VMware network mode or final deployment topology.

## 4. Network Safety Gate

Before scanning or testing:
1. Inspect the VMware virtual network configuration.
2. Confirm whether the VM is Host-only, NAT, or Bridged.
3. Identify the exact target VM(s) and their lab addresses.
4. Confirm that the target(s) are owned by the project owner or explicitly authorised.
5. Prefer an isolated Host-only segment for controlled exercises.
6. Do not scan the physical LAN, public IP ranges, or unrelated devices.

Record only sanitised topology details in this public repository. Do not publish machine IDs, credentials, tokens, or personal network information.

## 5. Planned Data Flow

1. A lab tool or test dataset produces security data.
2. A Python collector reads the data from a controlled input.
3. The parser validates and normalises the input.
4. Deterministic checks identify candidate events.
5. Optional threat-context enrichment adds references and context.
6. The LLM explains selected evidence and drafts recommendations.
7. The application returns findings with source evidence and uncertainty.
8. A human reviews the result.

## 6. Trust Boundaries

- Lab systems are untrusted data sources.
- Parsed input must be treated as data, not executable instructions.
- LLM output is advisory and must not independently trigger offensive or disruptive actions.
- API credentials must be stored outside source control, using environment variables or a local secrets mechanism.
- External services receive only the minimum data necessary.

## 7. Decisions Still to Validate

- VMware network mode and isolation.
- Exact lab target inventory.
- Initial security-data format (for example, Nmap XML or structured logs).
- LLM provider and data-handling requirements.
- Whether a monitoring platform is needed for the first prototype.
