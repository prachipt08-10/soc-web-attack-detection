# Web Attack Detection with Wazuh SIEM

A SOC-style lab project: detect a web directory scan on an Apache server using Wazuh, and write an incident report.

## What I built
- Apache web server on Ubuntu (10.0.2.4), monitored by the Wazuh agent
- Wazuh server (10.0.2.5) collecting and alerting
- Attacker machine: Kali Linux (10.0.2.15), all inside a private lab

## What happened
From Kali, I ran a directory scan (guessing pages like `/admin`, `/login`, `/phpmyadmin`, `/backup`). Apache answered every guess with **404 Not Found**.

| Wazuh rule | Level | Meaning |
|---|---|---|
| 31101 | 5 | Web server 400 error code |
| 31151 | 10 | Multiple web server 400 error codes from same source IP |

After 14 errors from one IP, Wazuh raised rule 31151. This matches **MITRE ATT&CK T1595.002 (Vulnerability Scanning)**, tactic **Reconnaissance**.

## Evidence
![Kali scan](fig1_kali_scan.png)
![Apache log](fig2_apache_log.png)
![Wazuh rule 31101](fig3_wazuh_rule31101.png)
![Wazuh rule 31151](fig4a_wazuh_rule31151.png)
![MITRE mapping](fig4b_wazuh_mitre.png)

## Recommendations
1. Block the source IP on the firewall or with Wazuh active response
2. Rate-limit requests per IP on Apache
3. Restrict admin pages such as `/phpmyadmin` and `/admin`
4. Keep monitoring the IP

## Full report
See the PDF in this repository: `Project4_Web_Attack_Detection_Report.pdf`

## Tools used
Apache2 · Wazuh · Kali Linux · Ubuntu · MITRE ATT&CK

*Lab project for learning. All machines were my own.*
