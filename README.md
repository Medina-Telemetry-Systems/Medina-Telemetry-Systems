<img alt="Medina Telemetry Systems: detection engineering and threat intelligence" src="assets/banner.png" width="100%">

## Documented, tested detection rules for newly disclosed vulnerabilities

Medina Telemetry Systems tracks newly disclosed and actively exploited vulnerabilities every day, and turns the ones that matter into detection rules for SIEMs and network sensors. Every rule is proven against test samples and documented, so the analysts who receive its alerts know exactly what it detects, and why. The rules are free to use under the Detection Rule License. We also publish threat intelligence reports: profiles of active threat groups and a weekly summary of what is being exploited.

## What we publish

| | |
|:--|:--|
| **Detection rules** | Sigma, Suricata and YARA rules, with conversions for Splunk, Microsoft Sentinel and Elastic |
| **Rule cards** | The rationale, source evidence, false-positive notes and test evidence behind each rule |
| **Advisories** | Plain-English guidance for important vulnerabilities that can't yet support a reliable rule |
| **ATT&CK coverage map** | Which MITRE ATT&CK techniques the rules cover, viewable in ATT&CK Navigator |
| **Threat actor profiles** | Sourced profiles of active groups: who they target, how they operate, and how to detect them |
| **Weekly intelligence summaries** | Newly exploited vulnerabilities and ransomware leak-site trends, with our assessments |

Rules, cards, advisories and the coverage map are in [**detections-public**](https://github.com/Medina-Telemetry-Systems/detections-public). Actor profiles and weekly summaries are in [**threat-intel-reports**](https://github.com/Medina-Telemetry-Systems/threat-intel-reports).

## Our standard

Every rule we publish includes:

- **Rationale:** what the rule detects, and why that part of the attack is the harmful part
- **Source evidence:** the vendor advisory, patch or proof of concept it is based on, quoted and linked
- **False-positive guidance,** written for the analysts who will receive the alerts
- **Test evidence:** proof that it fires on the attack and stays silent on normal activity
- **MITRE ATT&CK mapping** and a maturity status: experimental, lab-tested or stable

Rules are drafted with AI assistance, then validated by automated tests and reviewed by a person before publication. Severity is reported as the CVSS v3.1 base score.

## About

Former FBI Special Agent (counterintelligence and cyber investigations), Information System Security Specialist, and Cyber Threat Intelligence analyst, with 10 years across law enforcement, federal counterintelligence and cybersecurity. That includes numerous government contracts supporting the Intelligence Community and DoD. Specializes in turning threat intelligence and proof-of-concept exploit analysis into detection requirements and countermeasures, with a focus on Chinese and Russian state-sponsored threats.

Certifications: CISSP, CompTIA Security+, CompTIA CySA+, CompTIA PenTest+ and eJPT.

[LinkedIn](https://www.linkedin.com/in/uzoma-onwumere-160966273)
