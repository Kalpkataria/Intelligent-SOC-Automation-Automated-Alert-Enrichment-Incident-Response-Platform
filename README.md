# Intelligent SOC Automation
### Automated Alert Enrichment, Threat Intelligence & Incident Response Platform

![Status](https://img.shields.io/badge/Status-Under%20Development-orange)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-blue)
![SOAR](https://img.shields.io/badge/SOAR-Shuffle-orange)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![Docker](https://img.shields.io/badge/Docker-Deployment-blue)
![Security](https://img.shields.io/badge/Domain-Cybersecurity-red)

## Overview

Intelligent SOC Automation is a security orchestration, automation, and response platform designed to automate security alert enrichment, threat intelligence gathering, incident prioritization, and case management.

The project integrates Wazuh, Shuffle SOAR, VirusTotal, AbuseIPDB, and TheHive to establish a centralized SOC investigation workflow that reduces repetitive manual tasks and enables security analysts to focus on critical threats and incident response.

The platform simulates a real-world Security Operations Center (SOC) environment by combining security monitoring, automated investigation, threat intelligence, risk assessment, and incident management.

## Problem Statement

Modern Security Operations Centers receive thousands of security alerts every day. Manually investigating these alerts requires significant time and resources.

Common challenges include:

- Alert fatigue and excessive security alerts.
- Repetitive manual threat intelligence gathering.
- High numbers of false-positive alerts.
- Delayed incident investigation and response.
- Duplicate incident tickets.
- Lack of centralized investigation workflows.
- Difficulty prioritizing critical security incidents.

This project aims to address these challenges through automated security investigation and incident response workflows.

## Project Objectives

- Automate security alert enrichment and initial investigation.
- Integrate multiple threat intelligence platforms.
- Reduce repetitive SOC analyst workload.
- Correlate security events from multiple log sources.
- Implement risk-based alert prioritization.
- Reduce duplicate alerts and false positives.
- Automate incident case creation and documentation.
- Enable human-approved incident response actions.
- Monitor and evaluate SOC operational performance.

## System Architecture

```mermaid
flowchart TD
    A[Windows / Linux / Web Applications] --> B[Wazuh SIEM]
    B --> C[Webhook Integration]
    C --> D[Shuffle SOAR]

    D --> E[IOC Extraction]

    E --> F[VirusTotal API]
    E --> G[AbuseIPDB API]

    F --> H[Threat Intelligence Correlation]
    G --> H

    H --> I[Risk Assessment Engine]
    I --> J[Alert Deduplication and Prioritization]

    J --> K{Risk Level}

    K -->|Low| L[Log and Monitor]
    K -->|Medium| M[Analyst Review]
    K -->|High / Critical| N[Incident Escalation]

    M --> O[TheHive Case Management]
    N --> O

    O --> P[Human-Approved Incident Response]
    P --> Q[Incident Reporting]

    J --> R[SOC Dashboard]
    O --> R
    Q --> R
```

## Key Features

### 1. Security Monitoring and Alert Detection

- Collect security logs from Windows, Linux, and web applications.
- Detect suspicious authentication attempts and security events.
- Monitor endpoint and network-related activities.
- Generate security alerts using Wazuh detection rules.

### 2. Automated Alert Enrichment

- Receive SIEM alerts through webhooks.
- Automatically extract indicators of compromise (IOCs).
- Extract IP addresses, file hashes, URLs, usernames, and timestamps.
- Enrich alerts using external threat intelligence sources.

### 3. Threat Intelligence Integration

#### VirusTotal

- IP address reputation analysis.
- File hash investigation.
- Malicious URL and domain identification.
- Security vendor detection analysis.

#### AbuseIPDB

- IP reputation investigation.
- Abuse confidence score analysis.
- Historical abuse report analysis.
- Identification of potentially malicious IP addresses.

### 4. Risk Assessment and Prioritization

- Calculate risk scores using multiple security indicators.
- Evaluate alert severity and threat intelligence results.
- Consider authentication activity and affected assets.
- Classify incidents into Low, Medium, High, and Critical severity levels.

### 5. Alert Correlation and Deduplication

- Correlate related security events.
- Identify repeated alerts from the same source.
- Group related activities into a single investigation.
- Reduce unnecessary incident ticket creation.
- Consider trusted sources and historical activity to reduce false positives.

### 6. Automated Incident Management

- Automatically create investigation cases in TheHive.
- Attach enriched threat intelligence and supporting evidence.
- Assign incident severity and priority.
- Generate recommended investigation tasks.
- Maintain incident investigation timelines.

### 7. MITRE ATT&CK Mapping

- Map detected attack behaviors to relevant MITRE ATT&CK techniques.
- Provide contextual information about attacker behavior.
- Support structured security investigations.

### 8. Human-Approved Incident Response

- Recommend appropriate containment actions.
- Support analyst-approved temporary IP blocking.
- Support account restriction and endpoint isolation in authorized lab environments.
- Maintain audit logs of response actions.

### 9. SOC Performance Dashboard

- Total security alerts.
- Automatically enriched alerts.
- Alert severity distribution.
- Open and closed incidents.
- False-positive rate.
- Alert deduplication rate.
- Mean Time to Acknowledge (MTTA).
- Mean Time to Respond (MTTR).
- Average alert enrichment time.

### 10. Automated Incident Reporting

- Generate structured incident investigation reports.
- Document attack timelines and supporting evidence.
- Include threat intelligence findings.
- Provide MITRE ATT&CK mappings.
- Include remediation and containment recommendations.

## Technology Stack

| Technology | Purpose |
|------------|---------|
| Wazuh | SIEM, security monitoring and alert detection |
| Shuffle SOAR | Security orchestration and workflow automation |
| VirusTotal API | Threat intelligence and IOC enrichment |
| AbuseIPDB API | IP reputation and abuse analysis |
| TheHive | Incident investigation and case management |
| Python | Custom automation and risk assessment |
| Flask | Custom SOC dashboard |
| SQLite | Local application data storage |
| Docker | Containerized deployment |
| REST APIs | Communication between security platforms |
| Webhooks | Automated alert forwarding |
| JSON | Structured alert and evidence exchange |
| MITRE ATT&CK | Attack behavior classification |
| Windows / Linux | Security log sources |

## Attack Scenarios

| Attack Scenario | Automated Investigation | MITRE ATT&CK |
|-----------------|-------------------------|--------------|
| Brute Force | Failed login analysis and IP reputation | T1110 |
| Password Spraying | Multiple targeted accounts and authentication patterns | T1110.003 |
| Account Takeover | Suspicious successful logins and account changes | T1078 |
| Malware Detection | File hash investigation using VirusTotal | Behavior-dependent |
| Phishing | Suspicious URL and domain reputation | T1566 |
| Command and Control | Suspicious outbound connection analysis | TA0011 |
| Port Scanning | Source IP and targeted service analysis | T1046, where applicable |

## Automated Investigation Workflow

1. A suspicious security event occurs on a monitored system.
2. Wazuh collects and analyzes the security logs.
3. Wazuh generates a security alert.
4. The alert is forwarded to Shuffle through a webhook.
5. Shuffle extracts relevant indicators of compromise.
6. VirusTotal and AbuseIPDB enrich supported indicators.
7. The risk assessment engine evaluates the collected evidence.
8. Related alerts are correlated and duplicate alerts are identified.
9. Medium, High, and Critical incidents are forwarded to TheHive.
10. TheHive creates an investigation case containing relevant evidence.
11. The SOC analyst reviews the incident and recommended actions.
12. Authorized response actions are performed after analyst approval.
13. Investigation results are documented and displayed on the SOC dashboard.

## Example Investigation Scenario

### Brute-Force Authentication Attack

A suspicious source generates multiple failed authentication attempts against a monitored server.

Example alert:

```json
{
    "alert_id": "SOC-0001",
    "event_type": "authentication_failure",
    "source_ip": "203.0.113.45",
    "username": "admin",
    "failed_attempts": 50,
    "time_window_seconds": 120,
    "hostname": "linux-server-01",
    "successful_login": false
}
```

### Automated Enrichment

| Indicator | Simulated Result |
|-----------|------------------|
| VirusTotal malicious detections | 18 |
| AbuseIPDB confidence score | 95% |
| Failed login attempts | 50 |
| Risk score | 76/100 |
| Severity | High |
| MITRE ATT&CK | T1110 - Brute Force |
| Automated decision | Create investigation case |

TheHive receives the enriched alert and creates a high-priority investigation case containing supporting evidence and recommended investigation tasks.

Note: The IP address and enrichment results above are illustrative test data, not actual threat intelligence findings.

## Risk Assessment Model

The proposed risk assessment engine calculates a score between 0 and 100.

| Risk Factor | Maximum Weight |
|-------------|----------------|
| Failed authentication attempts | 30 |
| VirusTotal malicious detections | 25 |
| AbuseIPDB confidence score | 25 |
| Successful login after repeated failures | 20 |
| Total | 100 |

### Risk Classification

| Risk Score | Severity | Automated Action |
|------------|----------|------------------|
| 0–29 | Low | Record and monitor |
| 30–59 | Medium | Create case for analyst review |
| 60–79 | High | Create high-priority investigation case |
| 80–100 | Critical | Escalate and notify the analyst |

The scoring model is an initial custom heuristic and will be refined through testing. Missing threat intelligence must be treated as unknown rather than automatically considered safe.

## Proposed Project Structure

```text
Intelligent-SOC-Automation/
│
├── README.md
├── docker-compose.yml
├── requirements.txt
├── .env.example
├── .gitignore
│
├── config/
│   ├── settings.py
│   ├── risk_thresholds.json
│   └── trusted_sources.json
│
├── wazuh/
│   ├── rules/
│   ├── decoders/
│   └── integrations/
│
├── shuffle/
│   └── workflows/
│       ├── brute_force.json
│       ├── password_spraying.json
│       ├── account_takeover.json
│       ├── malware_detection.json
│       └── phishing_analysis.json
│
├── threat_intelligence/
│   ├── virustotal.py
│   ├── abuseipdb.py
│   └── enrichment.py
│
├── engine/
│   ├── risk_scoring.py
│   ├── correlation.py
│   ├── deduplication.py
│   └── mitre_mapping.py
│
├── incident_management/
│   ├── thehive_client.py
│   ├── case_manager.py
│   └── response_manager.py
│
├── dashboard/
│   ├── app.py
│   ├── templates/
│   └── static/
│
├── database/
│   ├── models.py
│   └── database.py
│
├── reports/
│   └── report_generator.py
│
├── sample_logs/
│   ├── authentication.json
│   ├── malware.json
│   └── phishing.json
│
├── tests/
│   ├── test_enrichment.py
│   ├── test_risk_scoring.py
│   ├── test_correlation.py
│   └── test_deduplication.py
│
└── docs/
    ├── architecture.md
    ├── installation.md
    ├── investigation_playbooks.md
    └── testing.md
```

## Installation and Configuration Plan

### Prerequisites

- Windows or Linux host system.
- Docker and Docker Compose.
- Python 3.x.
- Wazuh deployment.
- Shuffle SOAR deployment.
- Compatible TheHive deployment and license.
- VirusTotal API key.
- AbuseIPDB API key.
- Windows or Linux monitored endpoints.

### Environment Variables

The proposed application will use environment variables to securely manage credentials.

```env
VIRUSTOTAL_API_KEY=your_api_key
ABUSEIPDB_API_KEY=your_api_key

THEHIVE_URL=your_thehive_url
THEHIVE_API_KEY=your_api_key

SHUFFLE_WEBHOOK_URL=your_webhook_url

DATABASE_PATH=database/soc.db
```

Never commit actual API keys or credentials to the repository.

### Deployment Workflow

1. Deploy and configure Wazuh.
2. Install Wazuh agents on monitored endpoints.
3. Deploy Shuffle SOAR.
4. Deploy and configure TheHive.
5. Configure threat intelligence API credentials.
6. Establish Wazuh-to-Shuffle webhook integration.
7. Configure automated investigation workflows.
8. Implement the custom risk assessment engine.
9. Connect Shuffle with TheHive.
10. Deploy the SOC dashboard.
11. Validate the complete workflow using simulated security alerts.

Detailed installation commands will be added after the implementation and compatibility testing of the selected tool versions.

## Testing and Validation

The platform will be evaluated using controlled security scenarios.

| Test Case | Expected Result |
|-----------|-----------------|
| Repeated failed logins | Detect and enrich brute-force alert |
| Password spraying | Correlate multiple targeted accounts |
| Suspicious successful login | Escalate possible account compromise |
| Suspicious file hash | Retrieve VirusTotal intelligence |
| Suspicious IP address | Retrieve AbuseIPDB intelligence |
| Duplicate alerts | Correlate into an existing investigation |
| Trusted internal IP | Apply contextual risk assessment |
| API rate-limit error | Retry or flag for manual investigation |
| Threat intelligence unavailable | Mark enrichment status as unknown |
| High-risk alert | Automatically create TheHive case |
| Unauthorized response request | Prevent containment action |

## Performance Evaluation

The effectiveness of the platform will be measured using:

- Average manual investigation time.
- Average automated enrichment time.
- Percentage of successfully enriched alerts.
- Alert deduplication rate.
- False-positive rate.
- Incident creation success rate.
- Mean Time to Acknowledge (MTTA).
- Mean Time to Respond (MTTR).
- API reliability and failure rate.

### Alert Enrichment Success Rate

```text
Successfully Enriched Alerts
---------------------------- x 100
Total Eligible Alerts
```

### Alert Deduplication Rate

```text
Duplicate Alerts Suppressed
--------------------------- x 100
Total Received Alerts
```

### Investigation Time Reduction

```text
Manual Time - Automated Time
---------------------------- x 100
Manual Time
```

Actual performance results will be documented after implementation and controlled testing.

## Security Considerations

- Secure API credentials using environment variables.
- Implement least-privilege access controls.
- Validate incoming webhook requests.
- Use HTTPS for communication between services.
- Implement API rate-limit handling and retries.
- Maintain investigation and response audit logs.
- Avoid sending confidential files or sensitive internal information to public threat intelligence services.
- Do not treat threat intelligence reputation as conclusive proof of malicious activity.
- Require analyst approval before disruptive containment actions.
- Restrict all attack simulations to authorized laboratory environments.

## Development Roadmap

- [ ] Phase 1: Environment setup and tool deployment
- [ ] Phase 2: Wazuh log collection and alert detection
- [ ] Phase 3: Wazuh and Shuffle integration
- [ ] Phase 4: VirusTotal and AbuseIPDB integration
- [ ] Phase 5: Automated IOC enrichment
- [ ] Phase 6: Custom risk assessment engine
- [ ] Phase 7: Alert correlation and deduplication
- [ ] Phase 8: TheHive incident management integration
- [ ] Phase 9: Multiple attack investigation playbooks
- [ ] Phase 10: MITRE ATT&CK mapping
- [ ] Phase 11: Human-approved incident response
- [ ] Phase 12: SOC performance dashboard
- [ ] Phase 13: Automated incident reporting
- [ ] Phase 14: Testing and performance evaluation
- [ ] Phase 15: Documentation and final deployment

## Future Enhancements

- Integration with Splunk and Microsoft Sentinel.
- Integration with MISP threat intelligence platform.
- Advanced user and entity behavior analytics (UEBA).
- Automated phishing email analysis.
- Endpoint detection and response integration.
- Slack, Microsoft Teams, and email notifications.
- Role-based access control for SOC analysts.
- Advanced incident timeline reconstruction.
- AI-assisted incident summarization.
- Integration with cloud security log sources.
- Threat hunting and historical event correlation.

## Learning Outcomes

This project provides practical experience in:

- Security Operations Center workflows.
- SIEM and SOAR integration.
- Security alert monitoring and triage.
- Threat intelligence and IOC enrichment.
- Incident investigation and response.
- Alert correlation and false-positive reduction.
- MITRE ATT&CK framework.
- REST API and webhook integration.
- Security automation using Python.
- Incident case management.
- SOC performance measurement.
- Containerized security infrastructure.

## References

- [Wazuh Documentation](https://documentation.wazuh.com/)
- [Shuffle SOAR](https://shuffler.io/)
- [VirusTotal API Documentation](https://docs.virustotal.com/)
- [AbuseIPDB API Documentation](https://docs.abuseipdb.com/)
- [TheHive Documentation](https://docs.strangebee.com/)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [Docker Documentation](https://docs.docker.com/)

## Project Status

**Under Development**

The architecture, features, repository structure, and workflows described in this document represent the planned implementation. Features and performance results will be updated as development and testing progress.

## Disclaimer

This project is intended for educational, defensive cybersecurity, and authorized security research purposes only. All security testing and attack simulations must be performed in controlled environments with appropriate authorization.

---

**Intelligent SOC Automation — From Security Alerts to Actionable Intelligence.**
