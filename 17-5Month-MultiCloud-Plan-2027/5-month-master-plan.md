# 📅 5-Month Rigorous Master Plan — Multi-Cloud (AWS + Azure) & DevOps

> **Start:** Mon **Dec 28, 2026** | **End:** Sun **May 30, 2027** | **Duration:** **22 Weeks (440 Core Hours)**
> **Cadence (per Flyer):** Mon–Fri **2 hrs/day** (10 h/wk) + Sat–Sun **5 hrs/day** (10 h/wk) = **20 hrs/wk**
> **Rule:** *No module counts as DONE until it has (1) concise SRE notes, (2) a working CLI/lab artifact committed to Git, and (3) a 5-question recall check passed.*

---

## 🧭 High-Level Schedule Map

- **Month 1 (W01–W04):** `Dec 28, 2026 – Jan 24, 2027` → Hardware, Networking, Linux (21 mods), Git/GitHub (9), GitLab (12), Maven (6)
- **Month 2 (W05–W08):** `Jan 25 – Feb 21, 2027` → AWS Solution Architect (32 mods, Projects #1–#4)
- **Month 3 (W09–W12):** `Feb 22 – Mar 21, 2027` → Microsoft Azure (30 mods, Projects #1–#4) + AZ-104 Alignment
- **Month 4 (W13–W17):** `Mar 22 – Apr 25, 2027` → Terraform (18), Jenkins (14), Docker (18), Ansible (18), Kubernetes (22) + Projects #5–#8 (AWS & Azure)
- **Month 5 (W18–W22):** `Apr 26 – May 30, 2027` → Python (20), Prometheus/Grafana (8), GenAI/AIOps Capstone, Certs & Full Job Launch

---

# 🧱 MONTH 1 — Foundations: Hardware, Networking, Linux, Git, GitLab & Maven
**Dates:** Mon Dec 28, 2026 – Sun Jan 24, 2027 | **Hours:** 80 h

### W01 · Mon Dec 28, 2026 – Sun Jan 03, 2027 (20 h)
**Theme:** Hardware + Networking (Basic → Advanced) & Linux Core (Modules 1–6)
- **Mon–Tue (4 h) — Hardware Foundations (Flyer):**
  - CPU architecture (cores, threads, vCPU, hyperthreading), RAM/ECC/swap, Disk types (HDD/SSD/NVMe, IOPS, throughput), BIOS vs UEFI, RAID (0/1/5/10), NICs & server form factors
  - Map hardware specs to cloud instance sizing (`t3`, `m6i`, `c6i`, `Standard_D2s_v5`)
- **Wed–Thu (4 h) — Networking Foundations (Flyer):**
  - OSI 7 layers & TCP/IP model, IPv4/IPv6, **CIDR & Subnetting drills** (`/16`, `/20`, `/24`, `/26`, `/28` by hand!)
  - TCP 3-way handshake vs UDP, DNS resolution chain, DHCP, NAT/PAT, Routing tables, HTTP/HTTPS/TLS, Ports (22, 53, 80, 443, 3306, 5432, 6443, 8080, 9090, 3000)
  - Reuse existing notes: `04-Notes/01-Linux-and-Shell/DNSSEC_KSK_Rollover.md`
- **Fri (2 h) — Linux Modules 1–3:**
  - OS intro, distros (RHEL/Ubuntu/Debian), kernel basics, importance in DevOps, FHS (`/`, `/bin`, `/sbin`, `/etc`, `/var`, `/proc`, `/sys`, `/dev`, `/tmp`, `/usr`)
- **Sat (5 h) — Linux Modules 4–6 + Lab:**
  - Basic cmds (`ls`, `cd`, `cp`, `mv`, `rm`, `cat`, `less`, `head`, `tail`, `diff`, `comm`, `vi`/`vim`, `nano`, wildcards)
  - Admin cmds (`systemctl`, `top`, `htop`, `cron`, boot/runlevels, user/group basics)
  - Env vars (`env`, `printenv`, `export`, `PATH`, temporary vs permanent `.bashrc`/`/etc/profile`)
  - **Lab:** Set up WSL2/Ubuntu + SSH keys + practice 25 commands in terminal without GUI
- **Sun (5 h) — Deep Practice + Soft Skills #1:**
  - 3 h: Subnetting speed drill (10 VPC/VNet CIDR plans on paper) + Linux `systemd` unit walkthrough
  - 1 h: **AI Tool Drill:** Use Claude/Gemini to quiz you on OSI + CIDR + Linux FHS
  - 1 h: **Soft Skills #1 (Communication):** Record a 90-sec explanation of *"What happens when you type `https://google.com` in a browser"*
- [ ] **W01 Gate Passed**

### W02 · Mon Jan 04 – Sun Jan 10, 2027 (20 h)
**Theme:** Linux Administration, Storage, Packages & Permissions (Modules 7–14)
- **Mon–Tue (4 h) — Linux Modules 7–8:**
  - Networking cmds (`ip addr`, `ping`, `traceroute`, `ss`, `netstat`, `lsof`, `curl`, `wget`, `nslookup`, `dig`)
  - Linux Server Installation & boot process steps (BIOS/UEFI → GRUB → Kernel → systemd)
- **Wed–Thu (4 h) — Linux Modules 9–12:**
  - User Admin (`useradd`, `usermod`, `userdel`, `groupadd`, `su`, `sudo`, `/etc/passwd`, `/etc/shadow`, `/etc/sudoers`)
  - Package Mgmt: **RPM vs YUM vs DNF vs APT**, repo setup, source builds
  - File Mounting: `mount`/`umount`, `/etc/fstab` permanent mounts, NFS/CIFS, loop mounts
- **Fri (2 h) — Linux Modules 13–14:**
  - Archival (`tar`, `zip`/`unzip`, `gzip`, `bzip2`, `xz`, split/merge, verify)
  - Disk usage (`df -h`, `du -sh`, `lsblk`, `fdisk`, **inodes `df -i`**, `ncdu`, swap space)
- **Sat (5 h) — Deep Lab (Reuse Existing Repo Gold!):**
  - Re-execute **your existing lab** `11-Labs-and-Validation/09-RHEL810-Var-Disk-Outage-Lab.md` + `06-Advanced-Logrotate-System/`
  - Practice **inode exhaustion** & **deleted-open-file (`lsof +L1`)** troubleshooting from scratch
- **Sun (5 h) — Break-Fix + Resume Foundation:**
  - 3 h: Build a fresh Linux VM sandbox; break `/etc/fstab` (safe loop mount) & recover; configure `cron` + `logrotate`
  - 1 h: 20 Linux admin interview questions (`07-Interview-Prep/06-Linux-High-Load-Debug-Guide.md`)
  - 1 h: **Resume Prep #1:** Audit current resume bullets & pick single-column ATS template
- [ ] **W02 Gate Passed**

### W03 · Mon Jan 11 – Sun Jan 17, 2027 (20 h)
**Theme:** Linux Scripting/Debugging (Modules 15–21) + Git & GitHub (Modules 1–9)
- **Mon–Tue (4 h) — Linux Modules 15–17:**
  - Permissions (`chmod`, `chown`, `chgrp`, `umask`, **SUID/SGID/Sticky bit**)
  - Shell Scripting (variables, args, `if/elif/else`, `case`, `for`/`while`/`until`, functions, `set -euo pipefail`, error handling)
  - Process Mgmt (`ps`, `top`, `kill`/`pkill`/`killall`, `nice`/`renice`, `fg`/`bg`, zombie/orphan processes)
- **Wed (2 h) — Linux Modules 18–21:**
  - SSH (`ssh`, `scp`, `sftp`, `rsync`, key auth, `~/.ssh/config`, port forwarding)
  - Find & Search (`find`, `grep` regex, `locate`, `awk`, `sed`)
  - Debugging (`dmesg`, `/var/log`, `journalctl`, `strace`, `lsof`, `tcpdump`, `vmstat`, `sar`)
- **Thu–Fri (4 h) — Git & GitHub Modules 1–9:**
  - DVCS vs SVN, `init`/`status`/`config`/`log`/`help`, `clone`/`add`/`commit`/`push`/`remote`
  - Public/Private repos, Forking, Branch protection, PRs, Code review, GitHub Actions intro, Webhooks
  - `merge` vs `rebase`, conflict resolution, `fetch` vs `pull`, `stash`, `reset` (soft/mixed/hard) vs `revert`, `checkout`/`switch`, `cherry-pick`
  - Reuse: `04-Notes/02-Git-and-GitHub/`
- **Sat (5 h) — Hands-on Automation & Git Workflow Lab:**
  - Write a **defensive Bash script**: disk + memory + inode + failed-systemd-unit health monitor with `tar` log archival & email/webhook payload stub (`set -euo pipefail`)
  - Simulate a 2-branch Git conflict, resolve via **rebase**, then undo a bad commit via `git revert` and cherry-pick a hotfix onto `release` branch
- **Sun (5 h) — Linux Interview Drill + Soft Skills #2:**
  - 3 h: Complete Validation Labs #1–#3 (Unreachable SSH/Bastion, Tar/Find/Cron script, Zombie PPID hunt)
  - 1 h: Git Q&A drill (10 questions in `07-Interview-Prep/interview-prep.md`)
  - 1 h: **Soft Skills #2 (Problem Solving):** Write a 1-page incident post-mortem (RCA) for your disk exhaustion lab
- [ ] **W03 Gate Passed**

### W04 · Mon Jan 18 – Sun Jan 24, 2027 (20 h)
**Theme:** GitLab CI/CD (Modules 1–12) + Maven (Modules 1–6) + **Month 1 Gate**
- **Mon–Tue (4 h) — GitLab Modules 1–6 (NEW GAP!):**
  - GitLab vs GitHub vs Bitbucket, Groups/Subgroups, Roles (Guest → Owner), Group Variables/Secrets
  - SSH key auth vs PATs, MFA, Branch protection, GitLab Runner types (Shared/Group/Project) & executors (Shell/Docker/K8s)
- **Wed (2 h) — GitLab Modules 7–12:**
  - `.gitlab-ci.yml` structure (stages, jobs, `script`, `image`, `before_script`/`after_script`, `artifacts`, `cache`, `include`/`extends`, `rules`/`when`, parallel/matrix)
  - Blueprints for GitLab + Terraform & GitLab + Ansible pipelines (executed live in Month 4!)
- **Thu–Fri (4 h) — Maven Modules 1–6 (NEW GAP!):**
  - Install Maven + JDK, `MAVEN_HOME`/`PATH`, `mvn -v`
  - `pom.xml` structure, parent/child POMs, Build Lifecycle (`validate → compile → test → package → verify → install → deploy`)
  - Local repo (`.m2`), Maven Central vs Nexus/Artifactory (`settings.xml`), `groupId`/`artifactId`/`SNAPSHOT` vs Release
  - Dependency scopes (`compile`, `provided`, `runtime`, `test`, `system`), transitive deps & mediation, plugins (`compiler`, `surefire`, `assembly`)
- **Sat (5 h) — Month 1 Capstone Project:**
  - Build a sample Java Maven app → run unit tests (`mvn test`) → package JAR (`mvn package`) → wire a **`.gitlab-ci.yml` multi-stage pipeline** (lint/shellcheck + build + test + artifact upload) + commit clean `README.md` to GitHub/GitLab!
- **Sun (5 h) — 🔥 MONTHLY MOCK TEST #1 + Retro:**
  - 2 h: Timed 50-question assessment (Hardware, Networking/CIDR, Linux 70+ cmds, Git, GitLab, Maven) — **Pass Gate: ≥80%**
  - 2 h: Fix weak areas from mock test + push all Month 1 notes into `04-Notes/`
  - 1 h: **LinkedIn Prep #1:** Draft headline & About section (publish later after projects land)
- [ ] **W04 Month 1 Gate Passed (Score: ___%)**

---

# ☁️ MONTH 2 — AWS Solutions Architect Deep Dive (32 Mods · 30+ Services · Projects #1–#4)
**Dates:** Mon Jan 25 – Sun Feb 21, 2027 | **Hours:** 80 h | **Cost Safety:** Enable $5/$10 AWS Budget Alert & **destroy lab resources every Sunday!**

### W05 · Mon Jan 25 – Sun Jan 31, 2027 (20 h)
**Theme:** AWS Core, IAM, EC2, S3, CLI, Storage (Modules 1–11) + **AWS Project #1**
- **Mon–Tue (4 h) — Modules 1–5:**
  - Cloud Service/Deployment models, Regions, AZs, Edge Locations, Global Infrastructure
  - **IAM:** Users, Groups, Policies (JSON), Roles, Access/Secret Keys, Password policies, **MFA**
  - **EC2:** Linux & Windows instances, Key Pairs, Launch Types (On-Demand, Reserved, Spot, Savings Plans), Instance Families
- **Wed–Thu (4 h) — Modules 6–9:**
  - **S3:** Buckets, Object vs File vs Block, Metadata, Versioning, Lifecycle, **Glacier / Deep Archive**, Bucket Policy vs IAM Policy vs ACL
  - **AWS CLI:** install, profiles (`aws configure`), JSON/query/JMESPath scripting
  - **Apache HTTPD** on EC2 Linux + **Security Groups vs Elastic IPs**
- **Fri (2 h) — Modules 10–11:**
  - AMIs (types, custom AMIs) vs EBS Snapshots
  - **EBS vs EFS** comparison (gp3/io2, single-AZ vs multi-AZ NFS, mount targets)
- **Sat (5 h) — 🏆 AWS Project #1 (Static Website: S3 + CloudFront + Route 53 + ACM):**
  - Host static site on S3 (Block Public Access ON + CloudFront **OAC**), TLS cert via ACM, versioning, lifecycle rule, clean architecture diagram & `README.md`
  - Plus quick IAM least-privilege audit + EC2 Apache userdata script
- **Sun (5 h) — Hands-on Storage Lab + Soft Skills #3:**
  - 3 h: Create custom AMI from configured EC2, snapshot EBS volume, attach EFS across 2 AZs, test failover
  - 1 h: Watch targeted Veeramalla videos (#54–#64) as rapid review *only where needed*
  - 1 h: **Soft Skills #3 (Teamwork):** Prepare 1 STAR story on collaborating across infra/dev teams
- [ ] **W05 Gate Passed**

### W06 · Mon Feb 01 – Sun Feb 07, 2027 (20 h)
**Theme:** VPC Networking, ELB, ASG, Route 53, SNS & SQS (Modules 12–18) + **AWS Projects #2 & #3**
- **Mon–Tue (4 h) — Modules 12–13:**
  - **VPC:** CIDR planning, Public/Private subnets across 2+ AZs, Route Tables, Internet Gateway
  - **VPC Peering, Transit Gateway (TGW), NAT Gateway, NACLs vs Security Groups** (stateless vs stateful!)
- **Wed–Thu (4 h) — Modules 14–16:**
  - **ELB:** ALB vs NLB vs GWLB, Target Groups, Health checks, Listeners, SSL/TLS termination
  - **Auto Scaling Groups (ASG):** Launch Templates, Scaling policies (target tracking/step), Health checks
  - **Route 53 + GoDaddy:** Hosted Zones, Record types (`A`, `AAAA`, `CNAME`, `Alias`, `TXT`), **Routing Policies** (Simple, Weighted, Latency, Failover, Geolocation)
- **Fri (2 h) — Modules 17–18:**
  - **SNS** (pub/sub topics, fan-out, email/SQS/Lambda subscriptions)
  - **SQS** (Standard vs FIFO, visibility timeout, Dead-Letter Queues, decoupling)
- **Sat (5 h) — 🏆 AWS Project #2 (Secure Multi-AZ VPC) + 🏆 AWS Project #3 (Scalable EC2 + ALB + ASG):**
  - Build custom VPC across 2 AZs (public/private app/private DB subnets), NAT GW, bastion/SSM Session Manager, NACLs + SGs
  - Launch app behind ALB + ASG with CloudWatch CPU scaling alarm & SNS alert
- **Sun (5 h) — Break-Fix + Cost Cleanup:**
  - 3 h: Break-fix drill: block port in NACL (stateless return traffic!) & diagnose; test SNS → SQS fan-out pattern
  - 1 h: Scenario Q&A: EC2, IAM, VPC, ALB vs NLB, Route 53 failover
  - 1 h: **Billing hygiene:** Terminate NAT GW, ALB, EC2, EIPs → verify $0 idle spend!
- [ ] **W06 Gate Passed**

### W07 · Mon Feb 08 – Sun Feb 14, 2027 (20 h)
**Theme:** Serverless, Observability, CDN, Databases & PaaS (Modules 19–25) + **AWS Project #4**
- **Mon–Tue (4 h) — Modules 19–22:**
  - **Lambda:** Event triggers (S3, API GW, SQS, EventBridge), IAM execution role, cold starts, concurrency
  - **CloudWatch:** Metrics, Logs, Alarms, Dashboards, Log Insights, Composite alarms
  - **CloudTrail:** Management vs Data events, Trail logging to S3, compliance auditing
  - **CloudFront:** Edge caching, cache behaviors, OAC, signed URLs, WAF integration
- **Wed–Thu (4 h) — Modules 23–25:**
  - **RDS (SQL):** Engines (MySQL/Postgres), **Multi-AZ** vs **Read Replicas**, backups, Parameter Groups, subnet groups
  - **DynamoDB (NoSQL):** Partition/Sort key, GSIs/LSIs, On-Demand vs Provisioned capacity, TTL, Streams
  - **Elastic Beanstalk:** Supported platforms, deployment policies (All-at-once, Rolling, Immutable, Blue/Green)
- **Fri (2 h) — Architecture Lab Prep:**
  - Draw the **3-Tier Multi-AZ AWS Architecture** diagram (Route 53 → CloudFront + WAF → ALB → EC2 ASG → RDS Multi-AZ + S3 + CloudWatch)
- **Sat (5 h) — 🏆 AWS Project #4 (3-Tier Multi-AZ Web App: EC2 + ASG + ALB + RDS Multi-AZ + CloudFront):**
  - Deploy web tier (ASG in private app subnets) → RDS MySQL Multi-AZ (private DB subnets) → ALB (public) → CloudFront caching → CloudWatch alarms + SNS notifications
  - Capture screenshots, architecture diagram, cost estimate & tear-down notes in GitHub repo
- **Sun (5 h) — Serverless Mini-Lab + Interview Prep:**
  - 3 h: Build S3-upload → Lambda → DynamoDB metadata + SNS notification event pipeline
  - 1 h: AWS Database & Serverless interview Q&A (RDS vs DynamoDB, Multi-AZ vs Read Replica, Lambda limits)
  - 1 h: **Tear down RDS/ALB/NAT GW** + **Resume Prep #2:** Add AWS Projects #1–#4 draft bullets with metrics
- [ ] **W07 Gate Passed**

### W08 · Mon Feb 15 – Sun Feb 21, 2027 (20 h)
**Theme:** AWS Security, Governance, Cost & Containers (Modules 26–32) + **Month 2 Gate**
- **Mon–Tue (4 h) — Modules 26–28:**
  - **AWS Inspector:** Automated CVE scanning (EC2, ECR, Lambda), assessment workflows
  - **WAF & Shield:** Web ACLs, OWASP rules, rate limiting, Shield Standard vs Advanced, combined CloudFront/ALB defense
  - **KMS:** AWS Managed vs Customer Managed Keys (CMK), Key Policies, envelope encryption, key rotation, S3/EBS/RDS encryption
- **Wed–Thu (4 h) — Modules 29–30:**
  - **Billing & Cost Management:** Cost Explorer, Budgets, Trusted Advisor, Savings Plans, Right-sizing, Compute Optimizer
  - **AWS Organizations:** Management vs Member accounts, OUs, **Service Control Policies (SCPs)**, consolidated billing, Control Tower overview
- **Fri (2 h) — Modules 31–32:**
  - **ECS:** Task Definitions, Services, EC2 vs Fargate launch type, ECR integration
  - **EKS:** Control plane vs managed node groups vs Fargate, IAM IRSA overview (deep dive in W17!)
- **Sat (5 h) — Security & Governance Lab:**
  - Configure CMK in KMS → encrypt S3 bucket & test cross-role decryption failure/fix
  - Write sample SCP JSON policies (deny regions outside `ap-south-1`, deny disabling CloudTrail, deny S3 public access)
  - Build a quick **ECR + ECS Fargate** smoke deployment (destroy right after!)
- **Sun (5 h) — 🔥 MONTHLY MOCK TEST #2 (AWS SAA-Style) + Retro:**
  - 2 h 10 m: Timed **65-question AWS Solutions Architect-style mock** — **Pass Gate: ≥75%**
  - 1 h 50 m: Deep review of wrong answers + AWS Cost Audit ($0 idle check!)
  - 1 h: **Soft Skills #4 (Leadership):** Practice owning an architectural trade-off (cost vs HA vs security)
- [ ] **W08 Month 2 Gate Passed (Score: ___%)**

---

# 🔷 MONTH 3 — Microsoft Azure Deep Dive (30 Mods · 30+ Services · Projects #1–#4) + AZ-104 Prep
**Dates:** Mon Feb 22 – Sun Mar 21, 2027 | **Hours:** 80 h | *Note: Projects #1–#4 completed here; #5–#8 (CI/CD, TF, AKS) completed in Month 4.*

### W09 · Mon Feb 22 – Sun Feb 28, 2027 (20 h)
**Theme:** Azure Foundations, Governance, IAM, Entra ID, MFA & Key Vault (Modules 1–8) + **Azure Project #4**
- **Mon–Tue (4 h) — Modules 1–4:**
  - Azure Regions, AZs, **Paired Regions**, Availability Sets (Fault/Update domains)
  - Hierarchy: **Management Groups → Subscriptions → Resource Groups → Resources**, Azure Policy, Locks, Tags, **Budgets & Alerts**
- **Wed–Thu (4 h) — Modules 5–7:**
  - **Azure RBAC** (Built-in vs Custom roles, scope inheritance), IAM vs Entra ID
  - **Entra ID:** Users/Groups, **Service Principals vs Managed Identities** (System-assigned vs User-assigned), Conditional Access
  - **MFA** methods, configuration, enforcement & monitoring
- **Fri (2 h) — Module 8:**
  - **Azure Key Vault:** Keys, Secrets, Certificates, Access Policies vs RBAC, Soft-delete & Purge protection
- **Sat (5 h) — 🏆 Azure Project #4 (IAM, Entra ID, RBAC, MFA & Key Vault Lab):**
  - Build MG/RG governance structure, custom RBAC role JSON, Entra ID groups, Budget alert, Key Vault storing secret read by a **User-Assigned Managed Identity** (zero hardcoded creds!)
  - Re-read your own note `11-Labs-and-Validation/AKS-Zero-Trust-RBAC-Lab.md` to connect IAM → AKS
- **Sun (5 h) — AWS↔Azure Identity Mapping + AZ-104 Practice:**
  - 3 h: Build comparison cheat-sheet: `AWS IAM / STS / KMS / Org / SCP` ↔ `Entra ID / RBAC / MI / Key Vault / MG / Policy`
  - 1 h: AZ-104 Domain 1 (Manage Azure Identities & Governance) — 30 practice questions
  - 1 h: **Optional Check-in:** *If taking AWS SAA-C03, do 1 timed mock this weekend & schedule for Mar 7!*
- [ ] **W09 Gate Passed**

### W10 · Mon Mar 01 – Sun Mar 07, 2027 (20 h)
**Theme:** Compute, Storage, Disks, DNS, Watcher, VMSS & App Service (Modules 9–16) + **Azure Projects #1 & #2**
- **Mon–Tue (4 h) — Modules 9–11:**
  - **Azure VMs** (Linux/Win, SSH/public key, Bastion, Serial Console, Resource Locks, Tags, Backup/DR)
  - **Azure Storage:** Blob (Hot/Cool/Cold/Archive), File Share, Table, Queue; Redundancy (LRS/ZRS/GRS/RA-GRS)
  - **Azure Disks:** Managed Disk types (Standard HDD/SSD, Premium SSD, Ultra), tiers, snapshots, encryption
- **Wed–Thu (4 h) — Modules 12–14:**
  - **Pricing Calculator** (build realistic 3-tier monthly cost estimate PDF/export!)
  - **Azure DNS:** Public vs Private DNS Zones, Record sets, VNet links
  - **Network Watcher & Topology:** Connection Troubleshoot, IP Flow Verify, NSG Flow Logs, Packet Capture
- **Fri (2 h) — Modules 15–16:**
  - **VM Scale Sets (VMSS):** Uniform vs Flexible, Autoscaling rules, LB integration, Fault domains
  - **App Service:** App Service Plans, Deployment slots (blue/green swaps!), scaling, custom domains
- **Sat (5 h) — 🏆 Azure Project #1 (VM Mgmt) + 🏆 Azure Project #2 (HA Web App: VMSS + Azure LB):**
  - Deploy Win/Linux VMs with Availability Set + tags/locks + NSGs
  - Deploy **VMSS + Azure Load Balancer** with autoscale rule + test simulated load + document Advisor cost checks
- **Sun (5 h) — Deep Storage Lab + Optional AWS SAA-C03 Exam Window:**
  - 3 h: Configure Blob Lifecycle Management + Private DNS Zone + App Service staging slot swap demo
  - 2 h: **AZ-104 Domain 2 (Storage) & 3 (Compute)** practice quiz (30 Qs) — *or sit AWS SAA-C03 if booked!*
- [ ] **W10 Gate Passed**

### W11 · Mon Mar 08 – Sun Mar 14, 2027 (20 h)
**Theme:** Azure Networking Mastery (Modules 17–23) + **Azure Project #3**
- **Mon–Tue (4 h) — Modules 17–19:**
  - **VNet:** Address spaces, Subnets, VPN Gateway vs ExpressRoute concepts, Service Endpoints vs Private Endpoints
  - **VNet Peering:** Local vs Global peering, non-transitivity, gateway transit, costs
  - **NSGs & ASGs:** Priority rules (100–4096), Subnet vs NIC evaluation, Service Tags, troubleshooting effective rules
- **Wed–Thu (4 h) — Modules 20–23:**
  - **NAT Gateway:** Outbound SNAT, HA, comparison vs Public IP / LB outbound rules
  - **Azure Firewall:** Application/Network/DNAT rules, Firewall Policies, Threat Intel/IDPS, hub-spoke routing (UDRs!)
  - **Azure Load Balancer** (L4 Public/Internal, probes, rules, zonal redundancy)
  - **Application Gateway** (L7, **WAF**, SSL termination, URL-based routing, session affinity)
- **Fri (2 h) — Existing Repo Tie-In:**
  - Review your own `04-Notes/05-Cloud-AWS-Azure/AGIC-to-AGC-Migration.md` — map L7 App Gateway → AGC (Gateway API) for interviews!
- **Sat (5 h) — 🏆 Azure Project #3 (Secure Segmented VNet + Cross-Region Peering):**
  - Hub-Spoke / 3-tier VNet (Frontend, Backend, DB subnets) + NSGs + ASGs + NAT GW + Global VNet Peering + UDR check + Network Watcher verification + IP address strategy doc
- **Sun (5 h) — Networking Break-Fix + Soft Skills #5:**
  - 3 h: Break-fix NSG conflict + `az network watcher test-ip-flow` + test App Gateway URL routing rules
  - 1 h: AZ-104 Domain 4 (Virtual Networking) — 40 practice questions
  - 1 h: **Soft Skills #5 (Interview Presence):** Mock whiteboard walkthrough comparing `AWS VPC/ALB/WAF/SG/NACL` vs `Azure VNet/AppGW/WAF/NSG/ASG`
- [ ] **W11 Gate Passed**

### W12 · Mon Mar 15 – Sun Mar 21, 2027 (20 h)
**Theme:** Traffic Manager, CDN, Images, MySQL, Monitor/KQL, Storage Security & File Mounts (Modules 24–30) + **Month 3 Gate**
- **Mon–Tue (4 h) — Modules 24–27:**
  - **Traffic Manager:** Priority, Weighted, Performance, Geographic, Multivalue DNS routing & DR failover
  - **Azure CDN** / Front Door overview
  - **Custom Images & Snapshots** (Azure Compute Gallery, sharing across subscriptions)
  - **Azure Database for MySQL** (Flexible Server, HA, backup/PITR, private access, TLS)
- **Wed–Thu (4 h) — Modules 28–30:**
  - **Azure Monitor:** Metrics, Alerts, Action Groups, Application Insights, **Log Analytics & KQL queries** (`Heartbeat`, `AzureActivity`, `Perf`, `ContainerLogV2`)
  - **Storage Security:** SAS tokens (Account/Service/User Delegation), Entra RBAC, encryption at rest (CMK), Storage Firewalls/VNet integration, Defender/ATP
  - **Mount Azure File Storage:** SMB mount on Linux (`cifs-utils`) & Windows, persistent `/etc/fstab`, troubleshooting port 445
- **Fri (2 h) — KQL & File Share Hands-On:**
  - Write 10 reusable KQL queries in Log Analytics + mount Azure File Share inside a Linux VM
- **Sat (5 h) — Cross-Cloud Capstone Audit + Tear Down:**
  - Complete the full **AWS ↔ Azure 30-Service Comparison Matrix** (in your notes!) — interviewers *love* multi-cloud fluency
  - Tear down all idle Azure resources + verify Resource Group cleanup
- **Sun (5 h) — 🔥 MONTHLY MOCK TEST #3 (AZ-104 Full Timed Mock) + Retro:**
  - 2 h: **Full 60-question AZ-104 Mock Exam** (TutorialsDojo / MS Learn) — **Pass Gate: ≥78%**
  - 2 h: Deep review of weak domains; book **AZ-104 Exam for Sun Apr 4, 2027**
  - 1 h: **Resume Prep #3:** Add Azure Projects #1–#4 & Multi-Cloud skills matrix
- [ ] **W12 Month 3 Gate Passed (Score: ___%)**

---

# ⚙️ MONTH 4 — DevOps Automation, Containers & Kubernetes (Terraform · Jenkins · Docker · Ansible · K8s)
**Dates:** Mon Mar 22 – Sun Apr 25, 2027 | **Hours:** 100 h (5 Weeks!) | *Covers AWS Projects #5–#8 & Azure Projects #5–#8!*

### W13 · Mon Mar 22 – Sun Mar 28, 2027 (20 h)
**Theme:** Terraform IaC Mastery (Modules 1–18) + **AWS Project #8 & Azure Project #8**
- **Mon–Tue (4 h) — Terraform Modules 1–10:**
  - IaC principles, Providers & Resources, AWS + Azure provider auth (Service Principal / OIDC!)
  - Lifecycle: `init`, `fmt`, `validate`, `plan`, `apply`, `destroy`
  - **State Management:** `terraform.tfstate`, sensitive values, **Local vs Remote State** (S3 + DynamoDB locking / Azure Storage Blob lease locking!)
- **Wed–Thu (4 h) — Terraform Modules 11–18:**
  - `variables`, `outputs`, `locals`, `count` vs `for_each`, `dynamic` blocks, `data` sources, lifecycle rules
  - **Workspaces** (`dev`/`stage`/`prod`) vs folder/backend separation
  - **Modules:** Local vs Remote (GitHub / Terraform Registry), versioning, `terraform import` & state drift remediation
- **Fri (2 h) — Module Architecture Design:**
  - Structure reusable repo: `modules/` (`vpc`/`vnet`, `ec2`/`vm`, `s3`/`storage`, `iam`/`kv`, `rds`/`mysql`) + `envs/dev` & `envs/prod`
- **Sat (5 h) — 🏆 AWS Project #8 + 🏆 Azure Project #8 (Reusable Terraform Modules):**
  - Build **reusable Terraform modules** provisioning core AWS stack (VPC, EC2, S3, IAM, SG) + Azure stack (VNet, VM, Storage, Key Vault, NSG) with remote backends, `tflint`, and clean `README.md`
- **Sun (5 h) — Break-Fix Labs #9 & #10 + AZ-104 Final Review:**
  - 3 h: Simulate **state drift** (`terraform plan -refresh-only`) + **state lock hijack** (`force-unlock`) + `07-Interview-Prep/05-Terraform-State-Lock-Debug-Guide.md`
  - 2 h: **AZ-104 Final Timed Mock #2** (Target ≥85% — exam next Sunday!)
- [ ] **W13 Gate Passed**

### W14 · Mon Mar 29 – Sun Apr 04, 2027 (20 h)
**Theme:** Jenkins CI/CD (Modules 1–14) + GitLab+TF Integration + **AWS Project #5 & Azure Project #6** + **🎯 AZ-104 Exam**
- **Mon–Tue (4 h) — Jenkins Modules 1–8:**
  - Install (Linux/Docker), plugins, system/global tool config, backup & DR
  - Build scheduling: Manual, **Build Periodically (cron)**, **Poll SCM**, **GitHub/GitLab Webhooks**
  - Job types: Freestyle, Pipeline, Matrix, **Multibranch Pipeline**, Folder/Org jobs
- **Wed–Thu (4 h) — Jenkins Modules 9–14:**
  - **Declarative vs Scripted `Jenkinsfile`**, stages, steps, agents, `post`, `parallel`, credentials binding
  - **Master & Agent (SSH/JNLP)** distributed builds, User/RBAC security, Workspace cleanup & artifact mgmt
- **Fri (2 h) — CI/CD Security & GitLab Tie-In:**
  - No hardcoded secrets! Credentials store, **OIDC** concepts, `trivy`/secret scanning, integrate **GitLab CI `.gitlab-ci.yml` + Terraform plan/apply** (manual approval gate!)
- **Sat (5 h) — 🏆 AWS Project #5 + 🏆 Azure Project #6 (Infra Provisioning with Jenkins CI/CD):**
  - Build a Jenkins Declarative Pipeline (parameterized `dev`/`prod`, `plan → manual approval → apply/destroy`) provisioning AWS VPC/EC2/ELB *or* Azure VNet/VM/LB/VMSS
  - Document pipeline diagram, webhook trigger & secrets handling
- **Sun (5 h) — 🎯 TARGET EXAM: Microsoft AZ-104 (Apr 4, 2027):**
  - Morning: Quick skim of AZ-104 exam trap notes only (no cramming!)
  - Sit **AZ-104**! *(Pass or reschedule +7 days buffer without stalling W15.)*
  - Post-exam: Rest & celebrate 🎉
- [ ] **W14 Gate Passed / AZ-104 Status: _____**

### W15 · Mon Apr 05 – Sun Apr 11, 2027 (20 h)
**Theme:** Docker Mastery (Modules 1–18) + **AWS Project #6 & Azure Project #5**
- **Mon–Tue (4 h) — Docker Modules 1–12:**
  - Container vs VM (namespaces + cgroups!), Engine/`runc` architecture, Images & immutable layers
  - CLI (`run`, `ps`, `images`, `exec` vs `attach`, `inspect`, `stats`, `logs`, `cp`, `prune`), tagging, **Docker Hub / ECR / ACR**
- **Wed–Thu (4 h) — Docker Modules 13–18:**
  - `Dockerfile` mastery (`FROM`, `RUN`, `COPY` vs `ADD`, `ENV`, `ARG`, `EXPOSE`, `CMD` vs `ENTRYPOINT`, `HEALTHCHECK`, non-root `USER`)
  - **Multi-stage builds** & distroless/alpine image shrinking (target <50 MB!)
  - **Docker Networking** (`bridge`, `host`, `none`, `overlay`, custom DNS bridges) + **Volumes vs Bind Mounts** + `docker-compose.yml`
- **Fri (2 h) — Container Security:**
  - Scan custom images with **Trivy** (`HIGH`/`CRITICAL` gate), write `.dockerignore`, pin base image digests
- **Sat (5 h) — 🏆 AWS Project #6 + 🏆 Azure Project #5 (Python Docker Build & CI/CD):**
  - Containerize a Python Flask/FastAPI app with multi-stage Dockerfile + Trivy scan → Jenkins pipeline pushes tagged image to **ECR** (deploy ECS/App Runner or EC2) and **ACR** (Azure Web App for Containers / VM)
- **Sun (5 h) — 3-Tier Compose Lab + Portfolio Polish:**
  - 3 h: Build & test **3-tier `docker-compose.yml`** (frontend + Python/Node API + Postgres/Redis with persistent volume + custom bridge network + healthchecks)
  - 1 h: Docker interview drill (10 Qs in `07-Interview-Prep/interview-prep.md`)
  - 1 h: **Resume Prep #4:** Add Terraform, Jenkins & Docker projects; verify all GitHub links work
- [ ] **W15 Gate Passed**

### W16 · Mon Apr 12 – Sun Apr 18, 2027 (20 h)
**Theme:** Ansible Configuration Management (Modules 1–18) + GitLab + Ansible
- **Mon–Tue (4 h) — Ansible Modules 1–9:**
  - Agentless architecture vs Chef/Puppet, `ansible.cfg`, passwordless SSH + `~/.ssh/config`
  - YAML mastery & linting (`yamllint`/`ansible-lint`), Static vs Dynamic Inventory (AWS EC2 / Azure VM plugins!), Host/Group vars, Ad-hoc commands (`ping`, `shell`, `copy`, `service`, `--become`)
- **Wed–Thu (4 h) — Ansible Modules 10–18:**
  - **Ansible Vault** (encrypt/decrypt/ask-vault-pass), **Ansible Galaxy** & **Roles** (`ansible-galaxy init` full layout + `meta/main.yml`)
  - Playbooks, tags, error handling (`failed_when`, `changed_when`, `block`/`rescue`/`always`, `-vvv`), **Handlers & `notify`**, **Jinja2 templates (`.j2`)**, Variable precedence (22 levels — memorize top 6!)
- **Fri (2 h) — Existing Repo Tie-In:**
  - Extend `11-Labs-and-Validation/10-RHEL-Enterprise-Patch-Management/` with **Ansible Roles + Handlers + Vault**!
- **Sat (5 h) — Ansible Real-Time Automation Lab:**
  - Write reusable **Ansible Roles** (`common`, `docker`, `nginx-apache`, `app`) to configure freshly TF-provisioned cloud VMs with idempotent runs (0 changed on 2nd run!), Jinja2 config templates, Vault secrets, and **GitLab CI trigger**
- **Sun (5 h) — LinkedIn Overhaul + Prep for Warm Outreach:**
  - 3 h: Debug broken Ansible playbook + dynamic inventory test against AWS/Azure tagged VMs
  - 1 h: Ansible interview Q&A drill (idempotency, forks, Vault, roles, dynamic inventory)
  - 1 h: **LinkedIn Launch Prep:** Finalize headline, About, Skills (30+), Banner, **Featured top 3 GitHub repos**
- [ ] **W16 Gate Passed**

### W17 · Mon Apr 19 – Sun Apr 25, 2027 (20 h)
**Theme:** Kubernetes Mastery (Modules 1–22) + **AWS Project #7 (EKS) & Azure Project #7 (AKS)** + **🚀 Warm Outreach Starts!**
- **Mon–Tue (4 h) — K8s Modules 1–11 (Tie-in existing `04-Notes/04-Kubernetes/`):**
  - Architecture (Control Plane: API server, `etcd`, scheduler, controller manager; Worker: `kubelet`, `kube-proxy`, `containerd`)
  - K8s API & versions, Desired vs Actual state reconciliation, Pods/ReplicaSets/Deployments
  - **Rolling updates, Canary, Rollbacks**, Manual scaling, **HPA / VPA / Cluster Autoscaler**
- **Wed–Thu (4 h) — K8s Modules 12–22:**
  - Services (`ClusterIP`, `NodePort`, `LoadBalancer`), Ingress controllers & **Gateway API** (`04-Notes/04-Kubernetes/Gateway-API-01-Fundamentals.md`)
  - ConfigMaps, Secrets (Opaque/TLS/Registry), Namespaces, **Minikube on EC2** / `kind`, Logging (EFK/Prom/Grafana), `kubectl` imperative speed drills
- **Fri (2 h) — CKA Gap Sweep (Resume from 30/138 done!):**
  - Rapid sweep of KodeKloud **Security (RBAC/NetworkPolicy/TLS), Cluster Maintenance (`etcd` backup/upgrade), Storage (PV/PVC/SC), Troubleshooting**
- **Sat (5 h) — 🏆 AWS Project #7 (EKS + Terraform + Jenkins CI/CD) + 🏆 Azure Project #7 (AKS + Terraform + Jenkins CI/CD):**
  - Provision **EKS** (or **AKS** + verify Terraform manifest parity for both!) via Terraform → deploy containerized app via Jenkins CI/CD → expose via Ingress → configure HPA + ConfigMap + Secret + liveness/readiness probes
- **Sun (5 h) — 🔥 MONTHLY MOCK TEST #4 + Warm Outreach Launch:**
  - 2 h: Timed 60-Q test (Terraform + Jenkins + Docker + Ansible + Kubernetes) — **Pass Gate: ≥80%**
  - 2 h: K8s Break-Fix Labs #5–#8 (`OOMKilled`, Failed Rollback, `CrashLoopBackOff`, CoreDNS failure)
  - 1 h: **🚀 Warm Outreach Kickoff:** Turn on "Open to Work" (recruiters only) + send **10 targeted networking messages** to hiring managers/Cloud leads!
- [ ] **W17 Month 4 Gate Passed (Score: ___%)**

---

# 🐍 MONTH 5 — Python, Prometheus/Grafana, GenAI Capstone, Certs & Full Job Launch
**Dates:** Mon Apr 26 – Sun May 30, 2027 | **Hours:** 100 h (5 Weeks!)

### W18 · Mon Apr 26 – Sun May 02, 2027 (20 h)
**Theme:** Python for DevOps & Automation (Modules 1–20)
- **Mon–Tue (4 h) — Python Modules 1–9:**
  - Setup/venv, Data types, Strings/f-strings, Numbers, Lists/Arrays, Tuples, Dictionaries (nested!), Sets, Control flow (`if/elif/else`, `for`/`while`, comprehensions, generators)
- **Wed–Thu (4 h) — Python Modules 10–16:**
  - Functions (`*args`, `**kwargs`, lambdas, scope), **OOP** (Classes, `__init__`, inheritance, encapsulation, `__str__`), File & JSON/YAML handling (`with` context manager), Exception handling (custom exceptions), Scripting (`argparse`, `subprocess`, `cron`)
- **Fri (2 h) — Python Modules 17–20:**
  - **API Handling (`requests`)**: auth tokens, pagination, retries, JSON parsing
  - Overview of `pandas`/`numpy` for log/cost data + **Flask REST API** basics (`/health`, `/metrics`, webhook receiver)
- **Sat (5 h) — 🏆 Python DevOps Automation Lab (Lab #12 + REST Webhook):**
  - Script 1: **AWS Boto3 Orphan EC2/EBS/Snapshot Cost Cleaner** (with `--dry-run` + JSON report + Slack/Telegram webhook!)
  - Script 2: **Flask GitHub → Jira/Slack Automation Webhook** (Dockerized + unit tested with `pytest`!)
- **Sun (5 h) — Resume Freeze + Application Prep + CKA Mock #1:**
  - 2 h: **CKA KodeKloud Mock #1 + Lightning Lab** (track exact score & time per question)
  - 2 h: **Resume vFINAL:** ATS check (1–2 pages max, quantified achievements, top 6 GitHub repos, AZ-104 badge if passed!)
  - 1 h: Set up **Job Application Tracker** (Company, Role, Stack, Date, Referral, Stage, Notes) + send 10 outreach messages
- [ ] **W18 Gate Passed**

### W19 · Mon May 03 – Sun May 09, 2027 (20 h)
**Theme:** Prometheus, Grafana & Pipeline Observability (Modules 1–8) + **🚀 FULL JOB APPLICATIONS LIVE!**
- **Mon–Tue (4 h) — Prometheus & Grafana Modules 1–4:**
  - Pull vs push metrics, TSDB architecture, **Exporters** (`node_exporter`, `cAdvisor`, `kube-state-metrics`, custom app `/metrics`)
  - Setup via **Docker Compose** AND **Kubernetes Helm (`kube-prometheus-stack`)**
  - **PromQL** mastery (`rate`, `irate`, `sum by`, `histogram_quantile`, error budget burn rate) + **Alertmanager** routing/silences
- **Wed–Thu (4 h) — Prometheus & Grafana Modules 5–8:**
  - Grafana data sources, dashboards, panels (time series, gauge, stat, heatmap, table), variables, thresholds, alerts
  - **CI/CD Pipeline Monitoring:** Connect Jenkins / GitLab CI / ArgoCD metrics → Grafana dashboard (build duration, success/failure rate, queue time) + Slack/Teams alert rules
- **Fri (2 h) — Existing SRE Note Tie-In:**
  - Compare `Prometheus + Grafana` vs `Datadog` vs `Dynatrace` (reuse `07-Interview-Prep/02-Prometheus-vs-Datadog.md` & `04-Notes/07-Monitoring/02-Datadog-Alert-Fatigue.md`)
- **Sat (5 h) — 🏆 Full Observability Lab (Lab #13 + Alert Panic!):**
  - Deploy **kube-prometheus-stack** on `kind`/AKS/EKS + monitor sample Python Flask app + Jenkins/GitLab pipeline dashboard + fire a sustained `>90% CPU` Alertmanager alert with runbook link!
- **Sun (5 h) — Job Application Sprint #1 + CKA Prep:**
  - 2 h: **CKA `killer.sh` Simulator #1** (review every missed solution in detail!)
  - 2 h: **Apply to 15–20 tailored DevOps/Cloud/SRE roles** (custom keywords per JD!)
  - 1 h: 10 recruiter follow-ups + 30-min spoken drill on Observability & Golden Signals (Latency, Traffic, Errors, Saturation)
- [ ] **W19 Gate Passed**

### W20 · Mon May 10 – Sun May 16, 2027 (20 h)
**Theme:** Generative AI & AIOps Capstone (`MultiCloud +Devops.pdf` p.4) + **🎯 CKA EXAM TARGET**
- **Mon–Tue (4 h) — GenAI Core + AI-Assisted Engineering:**
  - GenAI fundamentals, LLMs, tokens/context/temperature, **Prompt Engineering** (few-shot, structured JSON, CoT)
  - AI-assisted SQL, Python, Terraform & Bash generation + **security review** (never trust blind AI IAM/K8s YAML!)
  - Compare **ChatGPT, Claude, Gemini** workflows in DevOps
- **Wed–Thu (4 h) — Embeddings, RAG, Agents & Security:**
  - NLP & embeddings basics, **RAG architecture** (chunking, vector store, retrieval + grounding)
  - AI Chatbot for internal SRE runbooks + AI Security Analysis (prompt injection, PII leakage, secret redaction!)
  - Bonus concepts from PDF: Document/Image/Code gen, Speech-to-text & AI transcription, Robotics & GenAI overview
- **Fri (2 h) — Streamlit Capstone Build:**
  - Wrap an **AIOps Log Analyzer / Runbook RAG Assistant** in **Streamlit** + Dockerfile (uses Python + LLM API + sample incident logs!)
- **Sat (5 h) — 🏆 End-to-End Multi-Cloud + DevOps + AI Capstone (Flagship Interview Project!):**
  - Combine everything on one repo README with diagram:
    `GitHub/GitLab → Maven/Python Test → Docker Multi-Stage + Trivy → Jenkins/GitLab CI → Terraform (AWS/Azure) → Ansible Config → K8s (EKS/AKS) → Prometheus + Grafana → AI Runbook Assistant (Streamlit)`
- **Sun (5 h) — 🎯 TARGET EXAM: CKA (Sun May 16, 2027) + Sprint #2:**
  - Morning: Sit **CKA** *(after scoring ≥85–90% on `killer.sh` #1/#2 — reschedule +7 days if below 80%)*!
  - Afternoon (2 h): **Job Application Sprint #2** (15–20 roles + 10 referrals) + celebrate 🎉
- [ ] **W20 Gate Passed / CKA Status: _____**

### W21 · Mon May 17 – Sun May 23, 2027 (20 h)
**Theme:** Deep Technical Mock Interviews, System Design & Portfolio Audit
- **Mon (2 h):** **Mock Interview #1 — Linux, Networking, Git/GitLab, Maven & Scripting** (record yourself & grade!)
- **Tue (2 h):** **Mock Interview #2 — AWS + Azure Architecture & Multi-Cloud Trade-offs** (VPC vs VNet, IAM vs Entra, RDS vs MySQL, EKS vs AKS)
- **Wed (2 h):** **Mock Interview #3 — Terraform, Jenkins, Docker, Ansible & Security (DevSecOps)**
- **Thu (2 h):** **Mock Interview #4 — Kubernetes, Troubleshooting, Prometheus/Grafana & Python/AIOps**
- **Fri (2 h):** **Behavioral & STAR Polish:** Lock 6 crisp STAR stories (Outage, Automation, Conflict, Tight Deadline, Cost Optimization, Security Incident)
- **Sat (5 h) — System Design Whiteboard Drills (3 Scenarios):**
  - Design 1: Highly Available 3-Tier SaaS on AWS & Azure (99.99% SLA, DR RPO<15m/RTO<1h)
  - Design 2: Zero-Downtime Multi-Cluster CI/CD + GitOps Release Pipeline with Canary Rollback
  - Design 3: 3rd-Party API Outage Resilience (Circuit Breaker, Redis Cache, SQS/Service Bus, Fallback — reuse `07-Interview-Prep/interview-prep.md` Scenario 11!)
- **Sun (5 h) — Portfolio Audit + Application Sprint #3:**
  - 3 h: Verify every pinned GitHub repo has: architecture diagram, reproduction steps, screenshots, clean `.gitignore`, **zero secrets**
  - 2 h: **Apply to 15–20 tailored roles** + follow up on Week 19–20 applications
- [ ] **W21 Gate Passed**

### W22 · Mon May 24 – Sun May 30, 2027 (20 h)
**Theme:** Final Interview Sprint, Salary Negotiation & Post-Program Transition
- **Mon–Wed (6 h):** Live coding & speed drills (write Dockerfile, K8s Deployment+HPA+Ingress, Terraform VPC module, Jenkinsfile, Bash/Python script **from blank file in 15 min each — zero AI!**)
- **Thu (2 h):** Live Peer/Mentor Full Mock Interview (60 min tech + 30 min feedback + gap patch)
- **Fri (2 h):** Salary research (target roles: DevOps / Cloud / Platform / SRE / Multi-Cloud Engineer), negotiation scripts, notice-period strategy
- **Sat (5 h) — Application Sprint #4 + Weak-Topic Surgical Review:**
  - 3 h: Patch the top 3 weakest topics surfaced during actual recruiter screens / mocks
  - 2 h: **Apply to 15–20 roles** + direct LinkedIn DMs to hiring managers
- **Sun (5 h) — 🏁 5-MONTH GRADUATION & CONTINUOUS PIPELINE:**
  - Complete final check of `syllabus-gap-matrix.md`
  - Archive completed labs, update `master-tracker.md` final metrics
  - Transition into **Maintenance Mode** (10 hrs/week interview prep + active pipeline until offer signed!)
  - Optional post-offer track: **CCDV-F (Claude Certified Developer Foundation)** using `10-AI-Learning-Roadmap/`
- [ ] **W22 COMPLETE — OFFER PIPELINE ACTIVE!**

---

## 🏆 Master Portfolio Index (All 16 Syllabus Projects Mapped)

| # | Cloud | Project Title (from PDFs) | Target Week | Status |
|---|-------|---------------------------|-------------|--------|
| AWS-1 | AWS | Static Website (S3 + CloudFront + Route 53 + ACM) | W05 | ☐ |
| AWS-2 | AWS | Secure Multi-AZ VPC (Subnets + NAT + NACLs + SGs) | W06 | ☐ |
| AWS-3 | AWS | Scalable Web App (EC2 + ELB + ASG + CloudWatch) | W06 | ☐ |
| AWS-4 | AWS | 3-Tier Multi-AZ App (EC2 + ASG + ALB + RDS + CloudFront + WAF) | W07 | ☐ |
| AWS-5 | AWS | AWS Infra Provisioning with Jenkins CI/CD | W14 | ☐ |
| AWS-6 | AWS | Python Docker CI/CD on AWS (Jenkins + ECR + ECS/Beanstalk) | W15 | ☐ |
| AWS-7 | AWS | EKS with Terraform + Jenkins CI/CD | W17 | ☐ |
| AWS-8 | AWS | Reusable Terraform Modules (15+ AWS Services) | W13 | ☐ |
| AZ-1 | Azure | Deploy & Manage Azure VMs (Win/Linux, AvSet, VMSS, Advisor) | W10 | ☐ |
| AZ-2 | Azure | HA Web App (VMSS + Azure Load Balancer) | W10 | ☐ |
| AZ-3 | Azure | Secure Segmented VNet (NSGs, Cross-Region Peering, IP Plan) | W11 | ☐ |
| AZ-4 | Azure | Azure IAM / Entra ID Setup (RBAC, MFA, Conditional Access) | W09 | ☐ |
| AZ-5 | Azure | Python Docker Build & Deploy with Jenkins CI/CD | W15 | ☐ |
| AZ-6 | Azure | Azure Infra (VMs, VNets, LB, VMSS) with Jenkins CI/CD | W14 | ☐ |
| AZ-7 | Azure | AKS / Kubernetes with Terraform + Jenkins CI/CD | W17 | ☐ |
| AZ-8 | Azure | Reusable Terraform Modules (15+ Azure Services) | W13 | ☐ |
