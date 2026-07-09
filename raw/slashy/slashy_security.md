---
site: slashy
source_url: https://www.slashy.com/security
crawled_at: 2026-07-06T23:16:04Z
---

Table of Contents

# Security & Architecture

Last updated: March 19, 2026

Enterprise-grade security for your most sensitive data.

Your trust is at the heart of our platform. We implement defense-in-depth security practices to ensure the confidentiality, integrity, and availability of your data.

### SOC 2 Type II

Certified

### CASA Tier 2

Annual audit

### Monthly Pentest

Independent audit

### Data Encrypted

At rest & in transit

## Data Privacy

### Do you use customer data to train AI models?

**No.** We do not use customer data to train our own models or any third-party models. Your data will never be used to train third-party LLMs. We ensure that AI service providers do not train on your data.

### Which AI providers do you use?

We use multiple AI providers to optimize for speed, accuracy, and cost. All providers guarantee to not retain or train on Slashy customer data:

- **OpenAI**
- **Anthropic**
- **Google**
- **Groq**

## Infrastructure & Security

### Storage of Customer Data

All customer data is stored on encrypted filesystems in PostgreSQL databases hosted, which runs on AWS cloud servers in the United States. Here's exactly what we store:

#### Email & Calendar Data

Email metadata (subject lines, sender/recipient, timestamps, labels), email content (message bodies, attachments), and calendar events are stored in our PostgreSQL database. This data remains stored in an encrypted format until you disconnect your Google account, at which point it is deleted within the timeline mentioned below. Access is tightly controlled and used only to provide the services you have opted into.

#### Agent Conversations

We store your conversations with the Slashy AI agent to provide context and improve your experience. All conversations are encrypted.

#### Memories

The AI agent stores key facts it learns about you, your work patterns, and preferences to provide personalized assistance. All memories are encrypted and can be viewed or deleted at any time.

#### Usage Logs

We maintain logs for debugging and support purposes. These logs contain no PII and access is tightly restricted to the team members who strictly need it to provide support.

#### User Preferences

Settings, custom labels, and UI preferences are stored to personalize your experience.

All data is encrypted both in transit (using TLS 1.2+) and at rest (using AES-256 encryption), following industry best practices.

### What security measures do you have in place?

We implement defense-in-depth with multiple layers of security controls:

- **Encryption:** TLS 1.2+ for data in transit, AES-256 for data at rest
- **SOC 2 Type II compliance:** Independently audited and certified
- **Regular security testing:** Monthly penetration testing and internal audits
- **Infrastructure security:** AWS and Supabase provide enterprise-grade physical and network security with stringent access controls
- **Secure authentication:** OAuth 2.0 with Google for user authentication, no password storage
- **Data isolation:** Logical separation of customer data with row-level security policies

### How does Slashy access my email and calendar?

Slashy connects to your Google account using OAuth 2.0, Google's secure authorization protocol. We only request the minimum permissions necessary to provide our service (read, send, and manage emails and calendar events). You can revoke access at any time through your Google Account settings. We never store your Google password or have access to accounts you haven't explicitly connected.

**Google-specific compliance:** Slashy undergoes annual CASA (Cloud Application Security Assessment) Tier 2 audits and complies with Google API Services User Data Policy.

### What are your backup and disaster recovery capabilities?

We maintain robust backup and recovery systems:

- **Automated backups:** Daily backups of all customer data
- **Recovery Time Objective (RTO):** Maximum 24 hours
- **Recovery Point Objective (RPO):** Maximum 24 hours
- **Backup retention:** 7 days, up to 14 days during active incident investigations

### What email security standards do you support?

Emails sent through Slashy inherit Gmail's SPF, DKIM, and DMARC protections. Since Slashy sends emails through your connected Gmail account, all outgoing messages automatically benefit from Google's email authentication and anti-spoofing measures.

### How do you protect against prompt injection?

Prompt injection is a technique where an attacker attempts to override or manipulate an AI assistant's instructions by inserting malicious text. Slashy includes multiple safeguards against these attacks:

#### Core protections

- **Input sanitization:** All user inputs and email content are sanitized to prevent injection attacks
- **Content boundaries:** Email content is contained within structured boundaries to separate untrusted content from system instructions
- **Length limits:** Content length limits prevent adversarial inputs from overwhelming the context
- **Writing style matching:** The agent learns your tone, formality, and writing style. Anomalous requests that don't match your patterns are flagged
- **Relationship context:** Memory of who you work with helps detect impersonation attempts

## Compliance & Auditing

### What compliance certifications do you hold?

SOC 2 Type II

Certified.

CASA Tier 2

Annual Cloud Application Security Assessment audit.

### Can I get a copy of your penetration test results?

Yes. We conduct monthly penetration testing by independent security firms. Our most recent test was completed by [Casco](https://casco.com/). We can share the executive summary with prospective enterprise customers under NDA. Contact us at [privacy@slashy.com](mailto:privacy@slashy.com) to request a copy.

### How often do you conduct security audits?

- **Annual:** SOC 2 audit and CASA Tier 2 assessment
- **Monthly:** Third-party penetration testing by independent security firms, internal security audits, and vulnerability assessments
- **Continuous:** Automated security scanning of web platform and infrastructure

### How do you handle data breaches?

In the unlikely event of a data breach, we follow a strict incident response protocol:

- **Notification:** Affected customers notified within 72 hours of discovery
- **Containment:** Immediate isolation and containment of affected systems
- **Forensics:** Full forensic analysis to determine scope and root cause
- **Remediation:** Implementation of fixes and preventive measures
- **Cooperation:** Full cooperation with relevant authorities and regulators

We maintain detailed logs and real-time monitoring with automated alerting to detect and respond to security incidents quickly.

### Do you have a bug bounty program?

Yes. Slashy operates a bug bounty program. Security researchers who responsibly disclose qualifying vulnerabilities in our production applications and services are eligible for monetary rewards. Reward amounts are determined at our discretion based on severity, impact, report quality, and exploitability. We acknowledge all reports within 48 hours and provide regular updates on triage and remediation.

How to report

Email [security@slashy.com](mailto:security@slashy.com) with a clear description of the issue, reproduction steps, and the potential impact. Please do not publicly disclose the vulnerability until we have confirmed remediation.

Program rules

- Only test against accounts you own. Do not access, modify, or exfiltrate data belonging to other users.
- Stop testing and report immediately if you encounter any user data.
- Do not perform denial-of-service, volumetric, or social engineering attacks.
- Do not use automated scanners that generate significant traffic.
- Give us a reasonable window (typically 90 days) to remediate before any public disclosure.

Out of scope

- Missing security headers, cookie flags, or SPF/DMARC configuration without demonstrated impact
- Self-XSS, clickjacking on unauthenticated pages, or issues requiring physical access to a device
- Rate-limiting, brute-force, or account-enumeration reports without material impact
- Vulnerabilities in third-party software or services we use but do not control
- Denial-of-service, volumetric, or resource-exhaustion attacks
- Reports generated solely by automated scanners

Safe harbor

We will not pursue legal action against researchers who act in good faith, comply with this policy, and make a reasonable effort to avoid privacy violations, data destruction, or service disruption. If you are unsure whether specific testing is authorized, contact us at [security@slashy.com](mailto:security@slashy.com) before proceeding.

## Your Data Control

### What control do I have over my data?

You have full control over your data in Slashy. We believe your data belongs to you, and we provide comprehensive tools to manage it:

- **Access your data:** View and download all data we store about you at any time
- **Delete your data:** Request complete deletion of your data. We'll remove it within 24 hours upon request
- **Revoke access:** Disconnect your account instantly through Google Account settings or within Slashy
- **Control AI features:** Disable AI-powered features entirely if you prefer
- **Manage preferences:** Configure exactly what data Slashy stores and processes

### How do you handle privacy?

We follow industry-standard privacy principles in everything we build:

- **Purpose limitation:** Your data is only used to deliver features you've requested
- **Privacy by design:** Privacy considerations are built into every feature from the start
- **Transparency:** We're clear about what data we collect and why
- **No selling of data:** We never sell your personal data to third parties

To exercise any data rights, contact [privacy@slashy.com](mailto:privacy@slashy.com). We respond to all requests within 30 days.

### Do you offer a Data Processing Agreement (DPA)?

Yes. We provide a Data Processing Agreement for enterprise customers that outlines our data handling obligations. The DPA is available on our [DPA page](https://www.slashy.com/dpa) or by contacting [privacy@slashy.com](mailto:privacy@slashy.com).

## Data Management

### Deletion of Customer Data

You can delete all your data at any time. Upon account disconnection or deletion request, we follow this timeline:

Immediate

Account access revoked, OAuth tokens invalidated, sync stopped

Within 24 hours

Hard delete from production systems (email and calendar data, AI memories, embeddings)

Within 7 days

Backups destroyed (up to 14 days during active incident investigations)

Data required by law (billing records) may be retained longer. Request immediate deletion at [privacy@slashy.com](mailto:privacy@slashy.com).

## Subprocessors

Slashy uses the following third-party service providers (subprocessors) that may process customer data. All subprocessors are bound by data processing agreements and are contractually obligated to maintain appropriate security measures.

### Cloud Infrastructure

| Provider | Purpose | Location |
| --- | --- | --- |
| Amazon Web Services (AWS) | Cloud infrastructure hosting | United States |
| Supabase, Inc. | Database and authentication | United States |
| Vercel | Frontend hosting and edge network | United States |

### AI/LLM Providers

| Provider | Purpose | Location |
| --- | --- | --- |
| OpenAI | AI inference (GPT) | United States |
| Anthropic | AI inference (Claude) | United States |
| Google | AI inference (Gemini) | United States |
| Groq | Low-latency AI inference | United States |

### Other Services

| Provider | Purpose | Location |
| --- | --- | --- |
| Stripe | Payment processing | United States |
| PostHog | Product analytics | United States |
| Sentry | Error monitoring | United States |
| Typesense | Search infrastructure | United States |
| Grafana Labs | Observability and monitoring | United States |
| Temporal Technologies | Workflow orchestration | United States |

## Resources

- [**Data Processing Agreement** \\
Review our standard Data Processing Agreement](https://www.slashy.com/dpa)
- [**Privacy Policy** \\
Learn how we collect, use, and protect your data](https://www.slashy.com/privacy)
- [**Terms of Service** \\
Review our terms and conditions](https://www.slashy.com/terms-of-service)

## Have Security Questions?

Our security team is here to help. Whether you need compliance documentation, want to discuss enterprise security requirements, or have questions about our practices.

[Contact Security Team](mailto:security@slashy.com)
