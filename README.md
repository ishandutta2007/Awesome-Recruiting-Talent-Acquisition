# Awesome-Recruiting-Talent-Acquisition

# Top Recruiting & Talent Acquisition Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Applicant Tracking, Candidate Pipelines & Self-Hosted Recruitment Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Recruiting & Talent Acquisition**. These tools help hiring teams post jobs, manage candidate pipelines, collaborate on interviews, and make evidence-based hiring decisions—replacing spreadsheets and email threads with structured workflows.

**Examples** include Greenhouse, Lever, Ashby, Workable, JazzHR, Breezy HR, Recruitee, Teamtailor, BambooHR, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence**, though maturity varies widely. **OpenCATS** is the most established self-hosted ATS, battle-tested but dated and lacking modern polish . **OpenRecruit** and **Niyam ATS** represent a newer generation with AI-assisted screening and modern stacks . **Horilla HR** and **Frappe HR** embed recruitment within broader HRMS suites . The gap versus SaaS is automation depth (no open-source equivalent to Greenhouse's structured hiring or Ashby's all-in-one analytics) and the operational burden of self-hosting.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Greenhouse](https://www.greenhouse.io/)**  
  Structured hiring platform emphasizing consistent interview kits, scorecards, and debrief workflows; widely adopted by mid-market and enterprise companies for reducing bias and improving hiring decisions.

- **[Lever](https://www.lever.co/)**  
  Talent acquisition suite combining ATS and CRM capabilities; strong for building talent pipelines and nurturing passive candidates alongside active applications.

- **[Ashby](https://www.ashbyhq.com/)**  
  All-in-one recruiting platform with ATS, scheduling, analytics, and sourcing; positioned as a modern alternative to Greenhouse and Lever with deeper native reporting.

- **[Workable](https://www.workable.com/)**  
  Recruiting software with job posting distribution, candidate sourcing, and collaborative hiring workflows; popular with small and mid-sized businesses.

- **[JazzHR](https://www.jazzhr.com/)**  
  Affordable ATS for small businesses; covers job posting, candidate tracking, and interview scheduling without the complexity of enterprise platforms.

- **[Breezy HR](https://breezy.hr/)**  
  Visual recruiting pipeline with drag-and-drop Kanban stages, video interviewing, and career site builder; suited for growing teams.

- **[Recruitee](https://recruitee.com/)**  
  Collaborative hiring platform with branded career sites, automated workflows, and team-based evaluation; popular in Europe.

- **[Teamtailor](https://www.teamtailor.com/)**  
  Recruiting platform with a strong employer branding focus, career site builder, and candidate experience features; widely used in the Nordics and expanding globally.

- **[BambooHR](https://www.bamboohr.com/)**  
  HR platform with an integrated ATS module; best for organizations that want recruiting within a broader HRIS rather than a standalone best-of-breed ATS.

## Open-Source GitHub Projects

- **[OpenCATS](https://github.com/opencats/OpenCATS)**  
  The most established open-source ATS (GPL-2.0, PHP/MySQL). Web-based, self-hosted, covering candidate management, resume parsing, job orders, pipelines, career portals, and recruiter workflows . **Caveats**: Documentation notes limitations around modern resume parsing, keyword search, and bulk recruiting; security and backups are the operator's responsibility; no vendor support .

- **[OpenRecruit](https://github.com/clawnify/OpenRecruit)**  
  Modern open-source ATS with a **verification-first AI screening approach**: every claim an AI makes about a candidate must be backed by a quote from the CV, mechanically checked against the uploaded document before counting. Unverified claims are excluded from scores. Includes Kanban pipeline, talent pools, reports, and audit trails. Positioned as an alternative to Workable, Greenhouse, Teamtailor, and Lever .

- **[Niyam ATS](https://github.com/imrohit4077/niyam)**  
  Full-stack ATS (FastAPI + React/TypeScript) with multi-workspace tenancy, configurable pipelines, interview kits and scorecards, referral tracking, e-signatures, and audit logging. Positioned as a modern alternative to Greenhouse, Lever, and SmartRecruiters .

- **[Horilla HR](https://github.com/horilla/horilla-hr)**  
  Comprehensive open-source HRMS (LGPL-2.1) with a **Recruitment module** covering job posting through onboarding, pipeline board, and candidate management . Self-hosted via Docker or source; broader HR suite than a standalone ATS, suitable for teams wanting one system for hiring and HR operations.

- **[Frappe HR](https://github.com/frappe/hrms)**  
  Open-source HR and payroll platform (GPL-3.0) with built-in recruitment/ATS, shift rostering, expense claims, and ERPNext integration . Part of the Frappe ecosystem; recruitment is one module among many.

### Additional Strong Open-Source Options

- **HRKit** — Local-first HR app (Python + SQLite, AGPL-3.0) with a **Recruitment module** featuring a candidate Kanban, AI-assisted scoring, and Gmail intake via Composio. Runs entirely on the HR person's laptop—no server, no Docker, no cloud account . Suited for solo recruiters or very small teams, not multi-user enterprise hiring.
- **Sudohired** — Open-source **autonomous AI recruiting agent** (Node/TypeScript + PostgreSQL) that sources candidates, sends personalized outreach via OpenAI + Resend, makes AI voice calls via Gemini + Twilio, and books interviews via Google Calendar. Full Kanban pipeline with agent execution . Bring-your-own API keys; Docker deployment. More of an outreach automation engine than a traditional ATS.
- **Rannx Job** — WordPress plugin (GPL) turning a WordPress site into a careers site with a built-in ATS: job postings, application forms, Kanban pipeline, interview scheduling, team roles, and CSV/XLSX export. No paid add-ons . Best for organizations already on WordPress wanting a lightweight hiring workflow.
- **Reqcore** — Emerging open-source ATS with AI-assisted shortlisting; offers hosted and self-hosted options, AGPLv3 core with some cloud features commercially licensed. Free tier limits to one active role with unlimited applicants .

**Frameworks for building custom systems**: For a **traditional self-hosted ATS**, **OpenCATS** is the most established but dated ; **OpenRecruit** and **Niyam** are modern alternatives with AI features and active development . For **recruitment embedded in a broader HR suite**, **Horilla HR** or **Frappe HR** cover hiring alongside payroll, attendance, and performance . For **solo recruiters or tiny teams**, **HRKit** runs locally without infrastructure . For **AI-driven outreach automation**, **Sudohired** demonstrates autonomous sourcing and engagement patterns . None match Greenhouse's structured hiring methodology or Ashby's analytics depth.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Open-source ATS maturity varies significantly**: OpenCATS is established but dated, with documented limitations in resume parsing, keyword search, and bulk recruiting . OpenRecruit and Niyam are modern but newer, with smaller communities. HRKit is local-first and AGPL-licensed, suited for solo use rather than enterprise hiring .
- **Self-hosting shifts responsibility to you**: Security patching, backups, TLS, and uptime are your operational burden—not the vendor's. OpenCATS documentation explicitly states security is the operator's responsibility and that community support is not a commercial help desk .
- **AI screening claims require scrutiny**: OpenRecruit's verification-first approach (every claim backed by a CV quote) is a meaningful pattern, but no open-source tool matches the structured interview methodologies and bias-reduction frameworks of Greenhouse or Lever .
- **Licensing varies**: OpenCATS is GPL-2.0, OpenRecruit and Niyam licenses should be verified on their repos, Horilla is LGPL-2.1, Frappe HR is GPL-3.0, HRKit is AGPL-3.0 . AGPL may have implications for hosted service distribution.

---

**Made for recruiters, hiring managers, and developers evaluating applicant tracking and talent acquisition infrastructure.**  
Let's make recruiting software more open, evidence-based, and operationally honest.
