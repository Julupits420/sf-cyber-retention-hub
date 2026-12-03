# Cyber Retention Hub (`sf-cyber-retention-hub`)

End-to-end **Service Cloud + Sales Cloud** retention and technical support hub modeled on real-world cybersecurity subscription operations, built and version-controlled in SFDX format via `sf` CLI and VS Code.

---

## Business Problem & Architecture
Support and retention specialists handling consumer cybersecurity subscriptions need unified visibility into device coverage, renewal windows, churn risk, and open support cases without toggling across disconnected screens.

### Implemented Data Model (`v1.0.8`)
* **`Subscription__c` (Custom Object):** Tracks subscription lifecycle, plan tier, renewal dates, auto-renew status, and billing health linked to `Account`.
* **`Account` Extensions:** Custom retention and customer health attributes supporting account-level risk visibility.
* **`Case` Extensions:** Custom technical support and escalation fields tying troubleshooting context directly to active subscriptions.
* **`Opportunity` Extensions:** Custom renewal and retention offer tracking fields for save-desk workflows.

---

## Roadmap & Build Progress
- [x] **v1.0.8 — Core Data Model & SFDX Source Control:** Custom `Subscription__c` object and retention fields on `Account`, `Case`, and `Opportunity` retrieved via `sf project retrieve start` and tracked under `force-app/main/default/`.
- [ ] **v1.0.9 — Console UX & Least-Privilege Security:** `Cyber Retention Hub` Lightning Console App, Dynamic Forms on `Case` and `Subscription__c`, OWD baseline, and `Cyber_Support_Agent` / `Retention_Specialist` Permission Sets.
- [ ] **Phase 2 — Declarative Automation & AI:** Record-triggered and screen Flows for renewal alerts, churn scoring, and Agentforce / Prompt Builder case summaries.

---

## Project Structure
* `force-app/main/default/objects/` — Custom object and field metadata (`Subscription__c`, `Account`, `Case`, `Opportunity`)
* `config/project-scratch-def.json` — Org definition template
* `scripts/` — Apex and SOQL utility scripts

## Local Setup (`sf` CLI)
```bash
git clone [https://github.com/Julupits420/sf-cyber-retention-hub.git](https://github.com/Julupits420/sf-cyber-retention-hub.git)
cd sf-cyber-retention-hub
sf org login web --alias cyber-dev
sf project deploy start --source-dir force-app --target-org cyber-dev
