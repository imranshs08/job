# ⏱️ Daily Execution Blueprint — 20 Hours / Week (No Excuses System)

> Directly modeled on your program flyer: **Mon–Fri: 2 hrs/day** + **Sat–Sun: 5 hrs/day** = **20 hrs/week (440 hrs over 22 weeks)**.

---

## 1. Weekday Blueprint (Mon–Fri · 2 Hours / Day)

| Time Block | Duration | Activity | Output Rule |
|------------|----------|----------|-------------|
| **Block A — Deep Concept** | `60 min` | Video / Docs / PDF Module (1.25× speed max, **pause & take active notes**) | 5–10 bullet SRE note (Why → Architecture → Commands → Traps) |
| **Block B — Hands-On Lab** | `45 min` | Type every CLI / YAML / TF / Python command yourself — **zero copy-paste** | Working command output / committed snippet in Git |
| **Block C — Active Recall** | `15 min` | Close notes → answer 3 interview questions aloud OR write 1 flashcard / quiz | Logged checkmark in `syllabus-gap-matrix.md` |

> **Golden Split (Non-Negotiable):** *60 min learn → 45 min build → 15 min recall.* Never spend 2 hours passively watching videos.

### Suggested Slot Options (Pick 1 & Lock It on Calendar!)
- **Early-Bird:** `06:00 – 08:00 AM` *(best retention before work interrupts)*
- **Split Shift:** `06:30 – 07:30 AM` (Block A) + `08:30 – 09:30 PM` (Blocks B & C)
- **Evening Block:** `07:30 – 09:30 PM` *(phones in another room, notifications off)*

---

## 2. Weekend Blueprint (Sat & Sun · 5 Hours / Day)

### Saturday — Deep Build Day (`5 hrs`)
| Block | Duration | Activity |
|-------|----------|----------|
| **Warm-up** | `15 min` | Review Mon–Fri notes + pick Saturday's Project / Lab goal |
| **Project Build Sprint 1** | `120 min` | Build core architecture / IaC / pipeline / container lab |
| **Break** | `15 min` | Walk away from screen — hydrate & reset |
| **Project Build Sprint 2** | `105 min` | Harden security (IAM/NSG/SG/non-root), verify health checks, capture diagram & `README.md` |
| **Git Push & Cleanup** | `45 min` | Commit code + screenshots to GitHub, **destroy idle billable cloud resources**! |

### Sunday — Break-Fix, Recall & Career Day (`5 hrs`)
| Block | Duration | Activity |
|-------|----------|----------|
| **Break-Fix / Full-Day Practice Slot** | `180 min` | Execute broken-scenario labs, re-run from blank file, or complete monthly mock exam |
| **Interview / Cert Drill** | `60 min` | Timed Q&A (AWS/Azure/CKA/KodeKloud/`killer.sh`) or AI mock interview |
| **Career / Soft Skills / Retro** | `60 min` | Resume/LinkedIn/STAR/outreach + fill **Weekly Scorecard** + plan next Monday! |

*(Per your flyer, if you have an extra **Full-Day Practice Session** window, use it strictly for re-doing failed labs or `killer.sh` simulations — never to skip weekdays.)*

---

## 3. Rules of Engagement (Anti-Drift Protocol)

1. **Zero-Zero Rule:** Never miss **two consecutive days**. Bad day? Do a **30-min minimum** (recall + 1 CLI drill) to keep the streak alive.
2. **Destroy Cloud Before Sleep:** Every AWS/Azure lab resource (NAT GW, ALB, RDS, EKS/AKS, Public IP, App GW) must be **terminated/deleted** after verification unless actively needed. Audit billing every Sunday.
3. **Zero Copy-Paste + Zero Blind AI:** Use Claude/ChatGPT/Gemini to *quiz, review, debug, and compare* — **never** to dump un-understood Terraform/K8s/Python into your portfolio.
4. **One Source of Truth:** Track *module checkboxes* in `syllabus-gap-matrix.md` and *weekly gates* in `5-month-master-plan.md`.
5. **Catch-Up Rule:** Fall >4 hours behind in a week? Do **not** push the schedule forward blindly — consume Sunday's 3-hr practice slot to recover. Only push cert dates by 7 days if a mock score is below gate.
6. **Public Proof Every Week:** Minimum **3 meaningful Git commits per week** (code, YAML, notes, lab runbooks — no empty chores!).

---

## 4. Monthly Gate Criteria (No Fake Progress)

| Gate | Date | Required Score / Deliverable | If Below Gate |
|------|------|------------------------------|---------------|
| **Month 1 Gate** | Sun Jan 24, 2027 | ≥80% Mock Test #1 + GitLab/Maven/Bash Capstone committed | Spend 2 extra weekend days closing Linux/GitLab gaps |
| **Month 2 Gate** | Sun Feb 21, 2027 | ≥75% AWS SAA-style Mock + AWS Projects #1–#4 documented + $0 idle bill | Redo weak VPC/IAM/RDS labs before starting Azure |
| **Month 3 Gate** | Sun Mar 21, 2027 | ≥78% AZ-104 Mock + Azure Projects #1–#4 + AWS↔Azure Matrix | Target 10-day review sprint before sitting AZ-104 (Apr 4) |
| **Month 4 Gate** | Sun Apr 25, 2027 | ≥80% DevOps/K8s Mock + Projects #5–#8 (TF/Jenkins/Docker/EKS/AKS) + 10 warm DMs sent | Prioritize K8s + TF fixes before W18 Python |
| **Month 5 Gate** | Sun May 30, 2027 | Python + Prom/Grafana + AI Capstone live + CKA `killer.sh` ≥85–90% + 60–80 apps sent | Continue 10 h/wk interview/maintenance loop until offer |

---

## 5. Weekly Scorecard (Copy & Log Every Sunday!)

```markdown
### Week __ Scorecard (Dates: ____ – ____)
- Hours logged: __ / 20 hrs  (Mon-Fri: __h | Sat-Sun: __h)
- Modules completed: __
- Labs/Projects committed to Git: __
- Git commits this week: __
- Cloud idle bill verified $0 / within budget? [ ] Yes [ ] No
- Hardest bug / production lesson learned:
- Confidence (1–5): __
- Biggest distraction to kill next week:
```
