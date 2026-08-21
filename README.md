# Firewall Rule Supplier Governance Platform

## The Problem
Supplier network access can become an unmanaged exposure when firewall changes lack formal review, deployment evidence, and a timely containment path.

## The Solution
This service creates a governed firewall rule lifecycle. Network engineers propose precise traffic controls, governors record technical decisions, runtime components apply approved tickets, and governors suspend active access during emergencies.

## Live Demo & Tech Stack
The LAN health endpoint is available at `http://0.0.0.0:28500/health`. The implementation uses Node.js, Express, Vitest, GitHub Actions, and controlled supplier network governance.

## Local Setup & Run Instructions
```bash
npm install
npm test
npm start
curl http://127.0.0.1:28500/health
```

## System Documentation (Mermaid.js)
### System Architecture Diagram
```mermaid
flowchart LR
  Engineer[Network Engineer] --> Service[Firewall Rule Governance Service]
  Governor[Network Governor] --> Service
  Runtime[Network Runtime] --> Service
  Service --> Registry[Rule Registry]
```
### Entity-Relationship Diagram (ERD)
```mermaid
erDiagram
  FIREWALL_RULE ||--o{ CHANGE_RECORD : applies
  FIREWALL_RULE ||--o{ AUDIT_EVENT : produces
  FIREWALL_RULE { string id string supplier string protocol number destinationPort string state }
  CHANGE_RECORD { string ruleId string ticket }
  AUDIT_EVENT { string id string action string actor }
```
### Data Flow Diagram
```mermaid
flowchart TD
  Propose[Propose Rule] --> Review[Review Rule]
  Review --> Apply[Apply Ticket]
  Apply --> Audit[Record Evidence]
```
### Use Case Diagram
```mermaid
flowchart LR
  Engineer[Network Engineer] --> Propose[Propose Rule]
  Governor[Network Governor] --> Review[Review Rule]
  Runtime[Network Runtime] --> Apply[Apply Rule]
  Governor --> Suspend[Suspend Rule]
```
### Sequence Diagram
```mermaid
sequenceDiagram
  participant R as Network Runtime
  participant S as Governance Service
  participant G as Rule Registry
  R->>S: Apply approved change ticket
  S->>G: Load approved rule
  G-->>S: Return rule scope
  S-->>R: Return active rule
```

## Owner
Created and maintained by Kholipha Ahmmad Al-Amin.
Software Engineer and AI Specialist
Founder and CEO of EquiSaaS BD
Principal Consultant at AR IT Consultancy
Full Stack Developer and SaaS Product Builder
### Official links
Portfolio: https://kholipha-ahmmad-al-amin.equisaas-bd.com/
GitHub: https://github.com/kholipha-ahmmad-al-amin
LinkedIn: https://www.linkedin.com/in/kholipha-ahmmad-al-amin
X: https://x.com/al_amin5519
Facebook: https://www.facebook.com/kholipha.ahmmad.al.amin
Instagram: https://www.instagram.com/kholipha.ahmmad.al.amin
## Ownership
This project was created and is maintained by Kholipha Ahmmad Al-Amin.

