# Project Charter — AI Cyber Threat Analyst

## 1. Purpose

AI Cyber Threat Analyst is a practical cybersecurity engineering project exploring how artificial intelligence can support security operations. The project will develop a controlled, documented prototype that processes security data, highlights potentially suspicious activity, and produces evidence-based analyst recommendations.

## 2. Problem Statement

Security teams work with large volumes of logs, alerts, and technical findings. Reviewing this information takes time and requires context. This project investigates how conventional security tooling, structured analysis, and a Large Language Model (LLM) can be combined to assist—not replace—a human analyst.

## 3. General Objective

Design, implement, and evaluate an AI-assisted security analysis workflow in an isolated and authorised laboratory.

## 4. Specific Objectives

- Establish and document a reproducible cybersecurity lab.
- Collect and parse selected security data using Python.
- Establish transparent baseline and detection rules.
- Enrich findings with relevant threat context, including MITRE ATT&CK where applicable.
- Integrate an LLM for bounded explanation and recommendation tasks.
- Evaluate output quality, limitations, false positives, and failure cases.
- Produce reproducible tests, technical documentation, and a final demonstration.

## 5. Scope

### In scope
- Systems and virtual machines owned by the project owner or explicitly authorised for testing.
- Network discovery and service assessment within a confirmed lab scope.
- Security-log parsing, event normalisation, rule-based analysis, and AI-assisted explanation.
- Controlled simulations and synthetic sample data.
- Human review of AI-generated findings.

### Out of scope
- Testing third-party systems without written authorisation.
- Uncontrolled scanning of public or shared networks.
- Autonomous exploitation, persistence, or disruptive actions.
- Treating LLM output as verified security evidence.
- Publishing credentials, tokens, personal data, or sensitive lab details.

## 6. Initial Technical Environment

| Component | Current baseline |
|---|---|
| Host operating system | Windows 11 |
| Virtualisation | VMware Workstation |
| Security VM | Kali Linux |
| Main implementation language | Python |
| Version control | Git and GitHub |
| AI integration | LLM provider to be selected after requirements review |

The exact virtual network mode and permitted target scope must be verified before active reconnaissance.

## 7. Expected Deliverables

- Project charter, architecture, and methodology.
- Documented lab topology and scope.
- Reproducible reconnaissance and data-collection exercises.
- Python source code and automated tests.
- AI-assisted analysis workflow with documented safeguards.
- Sample findings and evaluation report.
- Final demonstration and portfolio documentation.

## 8. Success Criteria

The project is successful when another technically competent person can:
1. Understand the architecture and authorised test scope.
2. Reproduce the documented lab exercises.
3. Run the analysis workflow on supplied sample data.
4. Trace each finding to its input evidence and analysis logic.
5. Identify where AI assistance is useful and where it can fail.

## 9. Engineering Principles

- Evidence before conclusions.
- Least privilege and controlled scope.
- Reproducibility and version control.
- Clear separation between deterministic detection and LLM-generated interpretation.
- Human validation for consequential decisions.
- No secrets or sensitive operational data in the public repository.

## 10. Project Status

This charter defines the initial baseline. Architecture and implementation decisions will be updated as the lab is verified and requirements are tested.
