# SOC Home Lab

A hands-on home-lab project for learning Security Operations Center (SOC) fundamentals, security monitoring, log analysis, and incident investigation.

> **Status:** In progress — this repository documents my learning environment and practical exercises. I will add evidence and investigation notes as each exercise is completed.

## Objectives

- Understand core SOC workflows and alert triage.
- Explore host and network security logs.
- Practice searching, filtering, and interpreting events.
- Learn how SIEM platforms support monitoring and investigation.
- Document findings clearly and reproducibly.
- Build a foundation in incident response and threat detection.

## Lab Environment

My learning environment uses virtual machines and Linux-based systems in an isolated home lab.

| Component | Purpose |
|---|---|
| Fedora / Linux | Main learning and administration environment |
| Kali Linux | Authorized security-testing lab |
| Virtual machines | Isolated practice targets and environments |
| Splunk | SIEM and log-search practice |
| Wazuh | Security monitoring and event-analysis practice |
| Elastic Stack (ELK) | Log exploration and analysis practice |
| Wireshark | Network traffic analysis |

The exact configuration and data sources may evolve as the lab develops. This table describes tools used for learning, not a claim that every component is continuously deployed together.

## Skills Practiced

- Linux fundamentals and log inspection
- SIEM navigation and search
- Security-event and log analysis
- Basic network traffic analysis
- Security monitoring concepts
- Investigation documentation

## Repository Roadmap

I plan to add the following material as I complete each exercise:

- [ ] Lab architecture diagram and setup notes
- [ ] Tool installation and configuration notes
- [ ] Sample log-analysis exercises
- [ ] SIEM search examples and screenshots
- [ ] Alert-triage and investigation case studies
- [ ] Detection notes mapped to relevant MITRE ATT&CK techniques
- [ ] Lessons learned and references

Only completed exercises will be marked as finished. Screenshots and reports will avoid exposing personal data, credentials, tokens, or sensitive network details.

## Suggested Repository Structure

```text
soc-home-lab/
├── README.md
├── docs/
│   ├── architecture.md
│   └── setup-notes.md
├── investigations/
│   └── README.md
├── detections/
│   └── README.md
└── screenshots/
    └── README.md
```

## Safety & Ethics

All security testing is performed only in systems and environments I own or have explicit permission to assess. This repository is for education and defensive security practice.

## Author

**Mohammad Farih K K**

- GitHub: [@mohammadfarih](https://github.com/mohammadfarih)
- LinkedIn: [mohammad-farih](https://www.linkedin.com/in/mohammad-farih-b98172425/)
- Email: [faarxho3@gmail.com](mailto:faarxho3@gmail.com)
