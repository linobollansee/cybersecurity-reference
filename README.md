# Cybersecurity Reference (Sorted by Frequency)

| Syntax / Keyword | Description | Freq | Example / Notes |
|------------------|-------------|------|-----------------|
| `Security Policy` | Organization-level rules and expectations for security | VC | Acceptable use, incident response, password policy |
| `OWASP Top Ten` | Most critical web app security risks — used for dev & audit checklists | VC | Injection, Broken Auth, XSS — use for mitigation priorities |
| `MFA / 2FA` | Multi-factor authentication to harden account access | VC | TOTP apps, SMS (weaker), or hardware keys (FIDO2) |
| `TLS / HTTPS` | Encrypts data in transit between clients and servers | VC | Enforce HSTS, use modern cipher suites and cert automation |
| `Encryption (at rest)` | Protects stored data using cryptographic algorithms | VC | Full disk encryption, DB column encryption, KMS integration |
| `Secure Coding` | Developer practices to avoid vulnerabilities | VC | Input validation, output encoding, principle of least privilege |
| `Identity & Access Management (IAM)` | Controls who can do what across systems | VC | RBAC, ABAC, least privilege, role reviews |
| `Patch Management` | Process to apply updates and fix vulnerabilities | VC | Timely package updates, vulnerability prioritization |
| `Vulnerability Management` | Discover, prioritize, remediate software flaws | VC | CVE tracking, scanners, SLAs for fixes |
| `Incident Response (IR)` | Procedures for detecting, containing, and recovering from incidents | VC | Playbooks, runbooks, communication plans |
| `SIEM` | Centralized log aggregation and alerting platform | C | Splunk, Elastic Security, Azure Sentinel |
| `Endpoint Detection & Response (EDR)` | Endpoint telemetry for detection and containment | C | CrowdStrike, Carbon Black, Microsoft Defender |
| `Network Segmentation` | Limits blast radius by separating networks | C | VLANs, subnet isolation, microsegmentation |
| `Least Privilege` | Grant minimum required permissions | C | Service accounts with scoped rights, ephemeral creds |
| `Secrets Management` | Secure storage and rotation of credentials and keys | C | HashiCorp Vault, AWS Secrets Manager |
| `Static Application Security Testing (SAST)` | Analyze source code for vulnerabilities early | C | Semgrep, SonarQube — integrated into CI/CD |
| `Dynamic Application Security Testing (DAST)` | Runtime scanning of applications for security issues | C | ZAP, authenticated scans with authorization scope |
| `Dependency Scanning` | Detect vulnerable third-party packages | C | Dependabot, `npm audit`, `pip-audit` |
| `Threat Modeling` | Identify threats & mitigations before development | C | STRIDE, attack trees, data-flow diagrams |
| `Zero Trust` | Trust no device/user by default; verify continuously | C | Conditional access, device posture checks |
| `WAF` | Web Application Firewall to block common attacks (defensive layer) | C | ModSecurity, cloud WAF rules — not a substitute for secure code |
| `Backup & Recovery` | Regular backups and tested restore procedures | C | Offsite backups, immutable snapshots, RTO/RPO definitions |
| `Secure CI/CD` | Embed SAST/DAST, dependency checks, and artifact signing into pipelines | C | Signed container images, pipeline secrets protection |
| `Access Reviews` | Periodic validation of permissions and accounts | C | Quarterly role & access recertification |
| `PKI / Certificates` | Manage issuance and lifecycle of TLS and identity certs | C | ACME cert automation, CA trust management |
| `Privilege Escalation Controls` | Prevent lateral movement and high-privilege misuse | C | JIT access, bastion hosts, session recording |
| `Penetration Testing (Ethical)` | Authorized security testing to validate controls (high-level) | LC | Performed under legal scope and rules of engagement |
| `Threat Intelligence` | Contextual data about adversaries and indicators of compromise | LC | Feeds, MITRE ATT&CK mapping for detection tuning |
| `Security Monitoring` | Continuous collection of metrics, logs, and alerts | LC | Prometheus metrics + SIEM for alerts |
| `Distributed Tracing for Security` | Correlate requests for forensic analysis | LC | OpenTelemetry traces used to investigate incidents |
| `Supply Chain Security` | Reduce risk from third-party components and builds | LC | SBOMs, signed artifacts, trusted build pipelines |
| `Container / K8s Security` | Hardening containers and orchestration platforms | LC | Image scanning, PodSecurityPolicies / OPA Gatekeeper |
| `Cloud Security Posture Management (CSPM)` | Automated cloud config & compliance checks | LC | Tools: Prisma Cloud, AWS Config, Forseti |
| `Data Classification & DLP` | Labeling data sensitivity and preventing data loss | LC | Identify PII, enforce DLP policies at exfiltration points |
| `Deception & Honeypots` | Early detection by luring attackers into decoy systems | LC | Canarytokens, dedicated honeynets for intel (defensive) |
| `Red Team / Blue Team / Purple Team` | Offensive testing vs defensive ops; collaborative tuning | LC | Exercises to validate detection & response capabilities |
| `Forensics` | Preserve and analyze evidence after incidents (legal chain) | LC | Disk imaging, timeline reconstruction, memory analysis |
| `Security Awareness Training` | Educate staff to reduce human risk vectors | LC | Phishing simulations, role-based training programs |
| `Regulatory Compliance` | Mappings to laws/standards for controls & audits | LC | GDPR, HIPAA, PCI-DSS — evidence collection & reporting |
| `Network IDS/IPS` | Detect and optionally block malicious network activity | R | Suricata, Snort — tuned to reduce false positives |
| `Application Security Architecture` | Design apps with defense-in-depth and secure patterns | R | Input sanitization layers, secure defaults, tokenization |
| `Key Management Service (KMS)` | Cloud-managed keys for encryption operations | R | AWS KMS, Google KMS with IAM controls & rotation |
| `Hardware Security Module (HSM)` | Tamper-resistant key storage for highest assurance | R | Cloud HSM, on-prem HSM for PKI or signing keys |
| `Business Continuity Planning (BCP)` | Ensure critical business functions after incidents | R | DR runbooks, alternate sites, incident communication |
| `Security KPIs / Metrics` | Measure security posture and program health | R | MTTR, mean time to detect, patching cadence, alert volume |
| `Privacy-by-Design` | Embed privacy considerations into systems & data flows | R | Minimize PII collection, anonymization, consent management |
| `Vulnerability Disclosure Policy` | Public policy for reporting bugs responsibly | R | Clear scope, contact, and reward or triage process |
| `Automated Remediation` | Scripted fixes for common, low-risk findings | R | Auto-upgrade packages, auto-block IPs after confirmed threats |
| `Endpoint Hardening` | Secure baseline configurations for workstations/servers | R | EDR, disk encryption, secure boot, OS baselines |
| `API Security` | Protect APIs from misuse and abuse | R | Rate limits, input validation, authz checks, schema validation |
