# 🚀 5-Month Rigorous Multi-Cloud (AWS + Azure) & DevOps Plan (2027)

> **Branch:** `plan/5-month-multicloud-devops-2027`
> **Start:** Monday, **December 28, 2026** *(next Monday after Dec 25, 2026)*
> **End:** Sunday, **May 30, 2027** *(22 Weeks · 5 Months · 440 Core Hours)*
> **Soft Launch / Warm Outreach:** **April 19, 2027** *(Week 17)*
> **Full Job Application Go-Live:** **May 3, 2027** *(Week 19)*

---

## 📋 Part 1 — Honest GitHub Repo Review (`imranshs08/job`)

Reviewed on **December 25, 2026** against commit `26e3a16` (last human commit: `edc9dd6` on **Oct 30, 2026**).

### ✅ What Is Already Strong (Keep & Reuse!)
1. **Real Production-Grade SRE Labs (Rare Portfolio Differentiator):**
   - `11-Labs-and-Validation/09-RHEL810-Var-Disk-Outage-Lab.md` — LVM `/var` outage & remediation runbook
   - `11-Labs-and-Validation/10-RHEL-Enterprise-Patch-Management/` — Ansible + DNF snapshot rollback lab
   - `11-Labs-and-Validation/05-Rundeck-Log-Exhaustion/` & `06-Advanced-Logrotate-System/` — CIS/STIG logrotate & self-healing scripts
   - `11-Labs-and-Validation/08-Dynatrace-Operator-AKS-KeyVault-Deployment.md` — AKS + Key Vault CSI + Dynatrace Operator
   - `11-Labs-and-Validation/AKS-Zero-Trust-RBAC-Lab.md` — Zero-Trust AKS RBAC & CA lockdown
   - `04-Notes/05-Cloud-AWS-Azure/AGIC-to-AGC-Migration.md` & `.html` — Zero-downtime AGIC → AGC migration guide
   - `04-Notes/01-Linux-and-Shell/DNSSEC_KSK_Rollover.md` — Deep DNSSEC lab & phase pages
2. **Strong Kubernetes & AI Head Start:**
   - **22+ structured CKA study notes** in `04-Notes/04-Kubernetes/`
   - **30/138 CKA schedule rows completed** in `03-Progress-Tracker/progress-tracker.md` (Core Concepts & Scheduling done!)
   - **CCDV-F 8-domain tracker & PDFs** already staged in `10-AI-Learning-Roadmap/`
3. **Working Automation Infrastructure:**
   - Live GitHub Pages Command Center (`index.html` dynamically parses `03-Progress-Tracker/progress-tracker.md`)
   - Automated CDN cache-busting workflow (`.github/workflows/scheduled-refresh.yml`)
   - Telegram webhook bot (`14-Telegram-Bot/`)

### ⚠️ Critical Issues Found in Existing Repo
| # | Issue | Evidence Found | Impact |
|---|-------|----------------|--------|
| 1 | **Stale & Contradictory Dates** | `README.md` says Start Aug 1 / Apply Jan 1 / CKA Jan 1 / AZ-104 Jan 15. `master-tracker.md` says "Today: Oct 21, 2026", CKA Feb 1 (and Jan 1), AZ-104 Nov 15 (and Feb 14 & Jan 15), Claude Cert Jan 5 (and Dec 6). `progress-tracker.md` says Start Aug 18, Apply Jan 31, CKA Mar 3, AZ-104 Dec 15 (and Mar 17). | Impossible to know what is actually due today |
| 2 | **Wrong Progress Counts** | `master-tracker.md` shows **22/53** for Phase 1 *and* **13/158** for Total. Actual recount of `03-Progress-Tracker/progress-tracker.md` is **24/158** (23 ✅ + 1 ☑: videos #1–13, #21–23, #29–36). | False progress reporting |
| 3 | **Broken Internal Links** | `master-tracker.md` links to `./05-Certifications/`, `./06-Interview-Prep/`, `./08-Video-Tracker/`, `./print/`, and `../devops-labs/` — folders were renumbered to `06-`, `07-`, `13-`, `15-`, and `devops-labs/` isn't in this repo. | Dead links across the tracker |
| 4 | **Momentum Gap (~8 Weeks)** | Last non-bot commit was **Oct 30, 2026** (`edc9dd6`); repo only received bot refresh commits since. | Need a crisp reset anchored to **Mon Dec 28, 2026** |
| 5 | **Root Directory Clutter & Secret Hygiene** | Root contains scratch/log artifacts (`active_directory_logins.txt`, `user.ldif`, `failed.txt`, `failed_log_raw.txt`, `clean_log.txt`, `log.txt`, `log2.txt`, `grep.txt`, `github_checks.json`, `runs.json`, `push_error.txt`, `titles.txt`). Also note an older branch `origin/agents/remove-sensitive-aws-key-commit` exists. | Poor recruiter first impression; audit root before pushing jobs live *(left untouched in this branch — review before cleanup)* |
| 6 | **Missing Syllabus Topics vs. Attached PDFs** | Zero dedicated coverage of **GitLab CI/CD (12 modules)** and **Maven (6 modules)**; thin coverage of **Hardware/RAID/BIOS**, **AWS Org/SCP/Inspector/WAF/Shield/KMS/Beanstalk/DynamoDB/SQS/EBS-vs-EFS**, **Azure Paired Regions/Disks/File Share Mounts/Network Watcher/Traffic Manager/CDN/MySQL/App Service/Storage Security**, **Python OOP/Flask/REST**, **Ansible Roles/Vault/Jinja2/Galaxy**, and **Prometheus+Grafana pipeline dashboards**. | Incomplete vs. attached 5-month Multi-Cloud + DevOps curriculum |

> **PDF Quality Catch:** In `Devops_Syllabus. (2).pdf` page 32, **Grafana Module 9** ("Control Flow - Decision Making, Looping, Branching") is a copy-paste typo from the Python syllabus (page 29). It has been excluded from Grafana and kept properly under Python.

---

## 🎯 Part 2 — Program Baseline (From Attached Flyer & 4 PDFs)

| Dimension | Specification (Source: Attached Flyer + 4 PDFs) |
|-----------|------------------------------------------------|
| **Program** | Multi Cloud with AWS & Azure + DevOps (5 Months) |
| **Weekday Effort** | **Mon–Fri: 2 hrs/day** = **10 hrs/week** |
| **Weekend Effort** | **Sat–Sun: 5 hrs/day** = **10 hrs/week** |
| **Total Core Hours** | **20 hrs/week × 22 weeks = 440 hrs** (+ optional full-day practice session) |
| **AWS Scope** | **32 Modules / 30+ Services / 8 Projects** (`Aws Syllabus (2).pdf` + `MultiCloud +Devops.pdf`) |
| **Azure Scope** | **30 Modules / 30+ Services / 8 Projects** (`Azure Syllabus .pdf` + `MultiCloud +Devops.pdf`) |
| **DevOps Scope** | **Linux (21 mods, 70+ cmds), Git (9), GitLab (12), Maven (6), Terraform (18), Jenkins (14), Docker (18), Ansible (18), Kubernetes (22), Python (20), Prometheus & Grafana (8)** (`Devops_Syllabus. (2).pdf`) |
| **Foundations** | **Hardware + Networking (Basic → Advanced)** (Flyer) |
| **AI Track** | **Generative AI, RAG, Prompt Engineering, Streamlit, AI Tools (ChatGPT, Claude, Gemini)** (`MultiCloud +Devops.pdf` p.4) |
| **Career Track** | **Soft Skills** (Comm, Teamwork, Problem Solving, Leadership, Interview) + **ATS Resume, Personal Branding, LinkedIn, Mock Tests, Real-World Projects** (Flyer) |

---

## 🗺️ Part 3 — 5-Month Architecture & Certification Targets

| Month | Weeks | Dates | Primary Focus | Hours | Gate / Milestone |
|-------|-------|-------|---------------|-------|------------------|
| **Month 1** | W01–W04 | Dec 28, 2026 – Jan 24, 2027 | Hardware, Networking, Linux (70+ cmds), Git/GitHub, **GitLab**, **Maven** | 80 h | Mock Test #1 + Linux/Git/Maven Capstone |
| **Month 2** | W05–W08 | Jan 25 – Feb 21, 2027 | **AWS Solutions Architect** (32 mods, 30+ services, Projects #1–#4) | 80 h | Mock Test #2 (AWS SAA-style) + Cost Cleanup |
| **Month 3** | W09–W12 | Feb 22 – Mar 21, 2027 | **Microsoft Azure** (30 mods, 30+ services, Projects #1–#4) + **AZ-104** | 80 h | Mock Test #3 + Cross-Cloud Matrix + AZ-104 Readiness |
| **Month 4** | W13–W17 | Mar 22 – Apr 25, 2027 | **Terraform, Jenkins, Docker, Ansible, Kubernetes** + Projects #5–#8 (AWS & Azure) | 100 h | Mock Test #4 + Resume/LinkedIn v1 + **Warm Outreach Starts (Apr 19)** |
| **Month 5** | W18–W22 | Apr 26 – May 30, 2027 | **Python, Prometheus/Grafana, GenAI/AIOps Capstone, Certs & Job Launch** | 100 h | **Full Applications May 3** + 4 Technical Mocks + Final Capstone |

### 🎓 Recalibrated Realistic Certification Targets
| Certification | Target Date | Why This Date Works |
|---------------|-------------|---------------------|
| **AWS SAA-C03** *(optional)* | **Mar 7, 2027** (End of W10) | 2 weeks of TutorialsDojo review after Month 2 AWS block |
| **Microsoft AZ-104** | **Apr 4, 2027** (End of W14) | Immediately follows Month 3 Azure block + builds on existing Azure/AKS labs |
| **CKA (Kubernetes)** | **May 16, 2027** (End of W20) | Builds on **30/138 KodeKloud rows already done** + W17 K8s intensive + killer.sh #1/#2 |
| **CCDV-F (Claude AI)** *(bonus)* | **May 30, 2027** (or post-offer) | Reuses existing `10-AI-Learning-Roadmap/`; don't let it cannibalize AWS/Azure/K8s/job switch |

---

## 📂 Files in This Folder

| File | Purpose |
|------|---------|
| [README.md](./README.md) | This overview, honest repo audit, timeline & cert targets |
| [5-month-master-plan.md](./5-month-master-plan.md) | Full **22-week syllabus-complete execution plan** (exact dates, modules, labs, 16 cloud projects, soft skills & career milestones) |
| [syllabus-gap-matrix.md](./syllabus-gap-matrix.md) | **Module-by-module checkbox tracker** mapping every PDF topic to existing repo assets vs. gaps |
| [daily-time-blocks.md](./daily-time-blocks.md) | **Mon–Fri (2h) & Sat–Sun (5h) schedule template**, non-negotiable rules, weekly scorecard, monthly gates & catch-up protocol |

---

## ⚡ Immediate Day-0 Actions (Before Mon Dec 28, 2026)

1. **Do NOT discard your existing repo work.** Keep `03-Progress-Tracker/progress-tracker.md` intact so your GitHub Pages dashboard (`index.html`) continues to render without breaking.
2. **Pre-flight tool setup (Sat–Sun Dec 26–27):**
   - Confirm WSL2/Ubuntu + VS Code + `git` + `docker` + `kubectl` + `terraform` + `ansible` + `python3` + `mvn` + `aws` + `az` CLI installed.
   - Set **AWS Budget Alert ($5 / $10)** and **Azure Cost Budget Alert** *before* creating any cloud resource.
   - Create fresh GitHub repo or folder structure for the 16 AWS/Azure portfolio projects.
3. **Commit to the clock:** Block **2 hrs Mon–Fri** and **5 hrs Sat–Sun** on your calendar before **Monday Dec 28, 2026**.
4. **Root hygiene (separate cleanup PR):** Move scratch logs/txt/json files out of repo root and inspect `origin/agents/remove-sensitive-aws-key-commit` before making this repo public-facing on LinkedIn/Resume.
