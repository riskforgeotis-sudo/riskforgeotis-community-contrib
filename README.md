# RiskForge OTIS — Community Contributor Repository

Welcome to the official community contribution repository for **RiskForge OTIS** (Open Threat Intelligence Service).

This repository accepts community-submitted **Incident Response Playbooks**, **AI Agent Prompts**, **N8N Automation Workflows**, and **Runbook Scripts**.

---

## 🌟 How It Works

1. **Fork this repository** and clone your fork.
2. Add your custom contribution file under the appropriate directory:
   - `agent_prompts/` — AI Agent prompts and role definitions
   - `ir_playbooks/` — Incident Response playbooks (NIST/SANS aligned)
   - `n8n_workflows/` — N8N workflow automation schemas
   - `runbooks/` — Forensic & remediation scripts
3. **Submit a Pull Request**.
4. Once reviewed and merged by maintainers, your submission automatically syncs to the live RiskForge OTIS platform!
5. **Earn Badges & Recognition**: You'll receive a **Verified Contributor** tag and your profile star counter will increase on the OTIS platform!

---

## 📄 Contribution Format

Submissions use YAML or JSON. Use the template files in `.github/templates/` for structure.

Example AI Agent Prompt (`agent_prompts/aws_iam_audit.yml`):
```yaml
title: "AWS IAM Stale Key Auditor"
category: "Security & Compliance"
tech_tags:
  - "AWS"
  - "IAM"
  - "Python"
description: "Audits IAM access keys older than 90 days and flags inactive credentials."
prompt: |
  You are an IAM Security Auditor. Analyze the provided credential report...
```

---

## 🛡️ License & Conduct
By contributing, you agree that your submission is open-source under the MIT License and contains no proprietary code or malicious payloads.
