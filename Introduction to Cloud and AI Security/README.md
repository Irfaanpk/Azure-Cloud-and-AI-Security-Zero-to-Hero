# Introduction to Cloud and AI Security

Cloud and AI workloads have changed how organizations build, deploy, and manage applications and data. As these workloads become more distributed and connected, security must be implemented across **identity, data, networking, applications, infrastructure, and AI systems**.

This section introduces the fundamental concepts required to understand and secure modern cloud and AI environments.

---

## 📚 Topics Covered

- What is Cloud Security?
- What is AI Security?
- Shared Responsibility Model
- Cloud Security Challenges
- AI Security Challenges
- Security Principles
- Cloud Security Controls
- Security Lifecycle

---

## 1. What is Cloud Security?

**Cloud Security** is the practice of protecting cloud-based infrastructure, applications, data, identities, and resources from unauthorized access, attacks, data loss, and other security threats.

Cloud security involves multiple security layers:

```text
                    Cloud Security
                         │
        ┌────────────────┼────────────────┐
        │                │                │
     Identity          Network           Data
        │                │                │
   Authentication    Firewalls        Encryption
   Authorization     NSGs             Access Control
   MFA               Private Link     Data Protection
        │                │                │
        └────────────────┼────────────────┘
                         │
                  Compute & Apps
                         │
                  Security Monitoring
```

### Main Goals of Cloud Security

- Protect identities and access
- Protect sensitive data
- Secure network communication
- Protect applications and workloads
- Detect security threats
- Prevent unauthorized changes
- Maintain availability and resilience
- Meet security and compliance requirements

---

## 2. What is AI Security?

**AI Security** is the practice of protecting AI applications, models, agents, data, identities, and supporting infrastructure from security threats and unauthorized use.

AI workloads introduce additional security considerations because AI systems can interact with:

- Sensitive data
- Users and identities
- External services
- APIs
- Applications
- Enterprise resources
- Other AI agents

A simplified AI security architecture:

```text
Users
  │
  ▼
AI Application / Copilot
  │
  ▼
AI Agent
  │
  ├── Identity
  ├── APIs
  ├── Models
  ├── Data
  └── Enterprise Resources
          │
          ▼
     Security Controls
```

### Main Goals of AI Security

- Protect AI data
- Secure AI identities and agents
- Control access to AI resources
- Protect AI applications and APIs
- Prevent sensitive data exposure
- Detect malicious activity
- Apply appropriate security guardrails
- Monitor AI workloads

---

## 3. Shared Responsibility Model

Cloud security is a **shared responsibility** between the cloud provider and the customer.

The exact responsibilities depend on the service being used.

```text
        Cloud Provider
              │
     ┌────────┴────────┐
     │                 │
Physical Security   Cloud Platform
     │                 │
Datacenters        Infrastructure
Hardware           Core Services
     │                 │
     └────────┬────────┘
              │
        Shared Security
              │
     ┌────────┴────────┐
     │                 │
   Provider          Customer
 Responsibility    Responsibility
                       │
                Identity & Access
                Data Protection
                Configuration
                Applications
                Endpoints
```

### Customer Responsibilities

Depending on the service, customers are generally responsible for areas such as:

- Identity and access management
- Data protection
- Resource configuration
- Application security
- Access permissions
- Security policies
- Workload configuration

### Azure Responsibilities

Microsoft is responsible for security of the underlying Azure infrastructure, including areas such as:

- Physical datacenters
- Physical network
- Physical hosts
- Azure platform infrastructure
- Physical security

> The customer's responsibilities increase as they have more control over the underlying infrastructure.

---

## 4. Cloud Security Challenges

Cloud environments introduce several security challenges.

### Identity and Access

Cloud resources can be accessed from many locations and devices.

Security controls include:

- Strong authentication
- Multi-factor authentication
- Conditional Access
- Role-based access control
- Least privilege
- Privileged access management

### Misconfiguration

Incorrectly configured cloud resources can expose:

- Storage
- Databases
- Virtual machines
- Applications
- Network services

### Data Protection

Organizations must protect sensitive data from:

- Unauthorized access
- Accidental exposure
- Data loss
- Data theft

### Network Security

Cloud workloads communicate across:

- Virtual networks
- Internet connections
- Private networks
- APIs
- PaaS services

These connections must be properly secured.

### Security Visibility

Organizations need visibility into:

- Resource activity
- Authentication activity
- Security alerts
- Vulnerabilities
- Network activity
- Threats

---

## 5. AI Security Challenges

AI workloads introduce security risks that are different from traditional applications.

### Data Exposure

AI applications may process sensitive organizational data.

Security must ensure that users and AI systems only access data they are authorized to use.

### AI Agent Identity

AI agents may perform actions on behalf of users or applications.

Therefore, agents require:

- Identity
- Authentication
- Authorization
- Access control
- Monitoring

### Prompt-Based Attacks

AI applications can be influenced by malicious or unexpected instructions.

Security controls should help prevent unauthorized behavior and protect sensitive information.

### Excessive Permissions

An AI agent with excessive permissions could potentially access or modify resources beyond what it actually needs.

This makes **least privilege** especially important for AI workloads.

### Third-Party and API Risks

AI applications may communicate with:

- External APIs
- Plugins
- Tools
- Data sources
- Other applications

Each integration increases the attack surface.

---

## 6. Core Security Principles

Several security principles are used throughout cloud and AI security.

### 6.1 Least Privilege

Users, applications, and agents should receive **only the permissions they need** to perform their tasks.

```text
User
  │
  ├── Required Permission ──► ALLOW
  │
  └── Unnecessary Permission ──► DENY
```

### 6.2 Defense in Depth

Security should use multiple layers instead of depending on a single security control.

```text
Identity Security
       ↓
Network Security
       ↓
Application Security
       ↓
Data Security
       ↓
Monitoring & Detection
```

If one security layer fails, additional layers can provide protection.

### 6.3 Zero Trust

Zero Trust follows the principle:

> **Never trust, always verify.**

Core Zero Trust principles include:

- Verify explicitly
- Use least privilege
- Assume breach

Zero Trust applies to:

- Users
- Devices
- Applications
- Networks
- Workloads
- Data
- AI agents

### 6.4 Secure by Design

Security should be considered during the design and development of a workload rather than added only after deployment.

### 6.5 Assume Breach

Security architecture should assume that a compromise may occur.

Organizations should therefore focus on:

- Limiting blast radius
- Detecting threats quickly
- Protecting critical resources
- Monitoring activity
- Responding to incidents

---

## 7. Cloud Security Controls

Cloud security uses different types of controls to protect workloads.

| Control | Purpose |
|----------|---------|
| Identity | Control who or what can access resources |
| Authentication | Verify identity |
| Authorization | Determine what an identity can access |
| Encryption | Protect data from unauthorized disclosure |
| Network Security | Control network communication |
| Access Control | Restrict resource access |
| Security Policies | Enforce organizational requirements |
| Monitoring | Collect and analyze security information |
| Threat Detection | Identify malicious activity |
| Vulnerability Management | Identify and remediate weaknesses |
| Backup | Protect against data loss |
| Incident Response | Respond to security incidents |

---

## 8. Preventive, Detective, and Corrective Controls

Security controls can also be categorized based on their purpose.

### Preventive Controls

Designed to prevent security incidents.

Examples:

- RBAC
- MFA
- Firewall rules
- Network restrictions
- Encryption
- Security policies

### Detective Controls

Designed to identify security events.

Examples:

- Security alerts
- Log monitoring
- Threat detection
- Vulnerability assessment
- Security analytics

### Corrective Controls

Designed to respond to or recover from security incidents.

Examples:

- Incident response
- Resource remediation
- Backup restoration
- Access removal
- Automated response

```text
Prevent
   ↓
Detect
   ↓
Respond
   ↓
Recover
   ↓
Improve
```

---

## 9. Security Lifecycle

Cloud security is a continuous process rather than a one-time configuration.

```text
        Identify
           ↓
        Protect
           ↓
         Detect
           ↓
        Respond
           ↓
        Recover
           ↓
        Improve
           │
           └──────────► Identify
```

A secure cloud environment should continuously:

1. Identify risks
2. Implement security controls
3. Monitor workloads
4. Detect threats
5. Investigate incidents
6. Respond to attacks
7. Recover affected resources
8. Improve security controls

---

## 10. Cloud Security vs AI Security

| Area | Cloud Security | AI Security |
|------|----------------|-------------|
| Identity | Users, applications, workloads | Users, applications, AI agents |
| Data | Storage and databases | Training, prompts, responses, enterprise data |
| Network | VNets, firewalls, private connectivity | APIs, AI endpoints, gateways, external services |
| Applications | Web apps, APIs, workloads | AI applications, agents, Copilots |
| Access | RBAC, authentication, authorization | Agent permissions, user permissions, application access |
| Monitoring | Logs, alerts, threat detection | AI activity, agent behavior, security events |
| Threats | Malware, unauthorized access, attacks | Data exposure, prompt attacks, excessive agent permissions, AI-specific threats |

Cloud and AI security overlap heavily, but AI introduces additional security concerns around **models, agents, prompts, AI data, and AI-driven actions**.

---

## 11. Summary

Cloud and AI security requires multiple layers of protection across the entire environment.

The key concepts introduced in this section are:

- **Cloud Security** protects cloud infrastructure, applications, identities, networks, and data.
- **AI Security** protects AI applications, agents, models, identities, and AI-related data.
- **Shared Responsibility** defines security responsibilities between Microsoft and the customer.
- **Least Privilege** limits unnecessary access.
- **Defense in Depth** uses multiple security layers.
- **Zero Trust** requires continuous verification.
- **Preventive, Detective, and Corrective Controls** provide different types of protection.
- **Security is a continuous lifecycle** of identifying, protecting, detecting, responding, and improving.

These fundamentals will be used throughout the remaining sections of **Azure Cloud and AI Security Zero to Hero**.
