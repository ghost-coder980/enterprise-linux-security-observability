# Enterprise Security Compliance Auditing, Centralized Log Aggregation & Infrastructure Observability

An end-to-end Linux infrastructure security and monitoring lab implemented on **CentOS Stream 9** using **OpenSCAP**, **Rsyslog over Mutual TLS**, **Prometheus**, **Node Exporter**, and **Grafana**.

## Key Results

- **CIS Level 1 Compliance (OpenSCAP):** Improved from **60.01%** (149 passed, 128 failed) to **96.43%** (272 passed, 5 failed) via automated remediation (**+36.42%** gain).
- **Encrypted Centralized Logging:** Mutual TLS (Port `6514`) log forwarding between client and central server using GnuTLS certificates and proper SELinux labeling (`syslog_conf_t`).
- **Real-Time Observability & Alerting:** Live CPU, RAM, Disk, and Network monitoring with Prometheus threshold alerts (`InstanceDown`, `HighCPUUsage`) visualized on Grafana (Dashboard ID `1860`).

## Lab Topology

| Role | Hostname | IP Address | Services |
| :--- | :--- | :--- | :--- |
| Central Server | `central-server.local` | `192.168.102.139` | Rsyslog (TLS Receiver), Prometheus, Grafana, Node Exporter |
| Client Node | `client-node.local` | `192.168.102.141` | OpenSCAP Target, Rsyslog (TLS Forwarder), Node Exporter |

## Documentation & Proof

- Full academic/project report: [docs/enterprise_security_observability_report.pdf](docs/enterprise_security_observability_report.pdf)
- Screenshots of baseline/post-remediation audits, encrypted log reception, Grafana metrics, and live `HighCPUUsage` alert firing (`99.90%`) are available in the [screenshots/](screenshots/) folder.

## Security Note

No private keys (`*.pem`) or raw credential files are committed to this repository. Use the provided scripts/templates to generate your own certificates in your lab environment.
