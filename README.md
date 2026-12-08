# Network Intrusion Detection System (NIDS)

## Project Overview
This project was completed as part of the CodeAlpha Cyber Security Internship.

The project demonstrates a Network Intrusion Detection System (NIDS) using Suricata. It monitors network traffic and generates alerts when traffic matches configured detection rules.

## Tools and Technologies
- Suricata 8.0.8
- Npcap
- Windows
- Custom Suricata detection rules

## Features
- Live network traffic monitoring.
- ICMP traffic detection.
- DNS query detection for example.com.
- Alert generation using custom rules.
- Log monitoring and analysis.
- Manual incident response procedure.

## Custom Detection Rules

### Rule 1 – ICMP Detection
Detects ICMP traffic and generates an alert.

Rule SID: 1000001

### Rule 2 – DNS Detection
Detects DNS queries containing the domain example.com.

Rule SID: 1000002

## Project Structure

```text
CodeAlpha_NIDS/
│
├── Rules/
│   └── local.rules
│
├── Configuration/
│   └── suricata.yaml
│
├── Logs/
│   └── fast_sanitized.txt
│
├── Screenshots/
│
├── Documentation/
│   └── Incident_Response_Procedure.txt
│
└── README.md
```

## Testing and Results
The detection rules were tested using live network traffic.

- ICMP testing was performed using the ping command.
- DNS testing was performed using nslookup example.com.
- Suricata successfully generated alerts for both tests.
- Alerts were recorded in fast.log.

## Incident Response
An incident response procedure is included in the Documentation folder. It describes how an administrator can investigate alerts and take appropriate manual response actions.

**Note:** This project currently operates in IDS alerting mode. Automatic traffic blocking has not been configured.

## Privacy and Security
Configuration files and log examples included in this repository should be sanitized before publication. Private IP addresses, network interface identifiers, and personal network details should not be exposed.

## Author
Completed as part of the CodeAlpha Cyber Security Internship.

## Disclaimer
This project is developed for educational and cybersecurity learning purposes.