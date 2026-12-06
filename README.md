<p align="center">
  <img src="assets/banner.svg" alt="Rithik Roy Thati — AI automation, agentic workflows, business systems" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/rithik-roy-thati"><img src="https://img.shields.io/badge/LinkedIn-rithik--roy--thati-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:thatirithikroy@gmail.com"><img src="https://img.shields.io/badge/Email-thatirithikroy%40gmail.com-7c5cff?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Open_to-Full--time_roles_·_Jan_2027-22d3ee?style=flat-square" alt="Open to full-time roles from January 2027">
  <img src="https://img.shields.io/badge/Based_in-Arizona,_USA-1c2350?style=flat-square" alt="Based in Arizona">
</p>

## 👋 About me

I'm a graduate student at **Arizona State University** (graduating December 2026). I build **AI-powered workflows and the apps around them**: agents that pull structured work out of messy input, then deterministic checks and a human approval step before anything is acted on.

- 🧠 **Focus:** AI automation, n8n agent workflows, business systems and integrations
- 🛠️ **Now:** Technical Lead (Experience & Integrations) on WALM OS, where I shipped a live Acumatica ERP billing integration and the platform's first real-robot connector
- 🎯 **Looking for:** full-time roles in AI automation, business systems / integration, and data, starting January 2027

## 🚀 Featured projects

### 🏆 WALM OS: Technical Lead, Experience & Integrations
<sub>Open Interoperability Technology (OIT) · with the TWAIN Working Group and Arizona State University · Sep 2026 – present</sub>

**A platform that connects robots from any brand to the business systems that service, lease and bill them.** I led the parts that face users and partners: the operations console, fleet analytics, and integrations with real robots and partner companies. I was also the team's technical contact for Acumatica ERP.

- 💸 **Acumatica ERP billing:** led the integration from research to live release. Robot usage now becomes Acumatica invoices automatically, held for an accountant's review and never billed twice. I demoed it to Acumatica's solution-architecture team.
- 🤖 **First real-robot connector:** built WALM's first connection to a real robot fleet (OpenRobOps, InOrbit), moving the platform from simulated to live data.
- 🖥️ **Atlas operations console** (React, TypeScript): fleet KPIs, robot detail pages, service events, work orders with SLA countdowns, and partner integration screens.
- 📊 **Fleet analytics API** (Python, FastAPI): the metrics behind every dashboard: availability, utilization, completed tasks, MTTR and charging cycles.
- 🧠 **AI service workflow** (n8n): AI writes a repair brief from real evidence, and a dispatcher approves it before any action.
- ☸️ **Deployment:** shipped every feature to a live Kubernetes cluster with Helm, with automated tests.

<table><tr>
<td align="center"><b>39</b><br><sub>merged changes</sub></td>
<td align="center"><b>6</b><br><sub>repositories</sub></td>
<td align="center"><b>~6,000</b><br><sub>lines of code</sub></td>
<td align="center"><b>89</b><br><sub>automated tests</sub></td>
<td align="center"><b>92</b><br><sub>teammate changes reviewed</sub></td>
</tr></table>

`Python` `FastAPI` `React` `TypeScript` `PostgreSQL` `Kubernetes` `Helm` `Docker` `Acumatica ERP` `Robotics APIs` `n8n` · *Code is hosted on the project's private GitLab*

<table>
<tr>
<td width="50%" valign="top">

### [ActionReady](https://github.com/Rithikroyt/Action-Ready---AI-Meeting-Assistant)
**Meeting notes → action plans, checked against reality.**

A two-agent n8n workflow extracts commitments, a reviewer agent verifies each one against the source notes, and tool calls check every owner's recorded workload and capacity. If the records don't support the plan, it's blocked before anyone can approve it.

`n8n` `AI agents` `Next.js` `TypeScript` `human-in-the-loop`

[**Live demo →**](https://action-ready-ai-meeting-assistant.vercel.app)

</td>
<td width="50%" valign="top">

### 🔒 CIS 515 Weekly Newsletter *(private repo)*
**Weekly class discussion → a reviewed newsletter.**

n8n workflows turn a week of Yellowdig activity into a newsletter. A reviewer approves it by email, then it's published to a Next.js site. Student data is kept out of the repo by design.

`n8n` `Gmail approval` `Next.js` `Docker` `MCP`

[**Live site →**](https://cis-515-weekly-yellowdig-posts-news.vercel.app)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [OmniData AI Analytics Studio](https://github.com/Rithikroyt/ai-analytics-studio)
**An AI analytics workspace.**

A React + Vite app for exploring data with AI assistance, built on Base44.

`React` `Vite` `Tailwind` `JavaScript`

[**Live app →**](https://ai-analytics-studio.base44.app)

</td>
<td width="50%" valign="top">

### 🔒 Growth Signal *(in progress, private)*
**Explainable next-best actions for revenue teams.**

Combines sales, CRM, campaign and engagement data into recommended actions, each with its evidence, AI review, deterministic guardrails, a human approval step and outcome analytics.

`TypeScript` `AI review` `guardrails` `analytics`

</td>
</tr>
</table>

## 🤝 Team projects I've contributed to

| Project | What it does | What I built |
|---|---|---|
| **[HomeLens AI](https://github.com/kjodhpur/HomeLensAI)** · [live](https://homelensai.vercel.app) | Turns customer review text into early-warning signals for home-service managers | The backend (risk logic, model loading, tests) and the Streamlit command-center front end |
| **GrantI** · [live](https://granti-rouge.vercel.app) *(private repo)* | Ranks private foundations for a nonprofit using IRS Form 990-PF filings | The data pipeline for 2019–2026 filings, matching recipients to the IRS Business Master File, rule-based grant classification (no LLM), ranking and scoring, and the onboarding wizard |
| **[Relay](https://github.com/devkb12/Relay)** · [live](https://relay-two-lovat.vercel.app) | An AI study assistant for coordinating group study sessions | The Next.js study room, scheduler, debrief, demo data, product tour, deployment setup and visual identity |
| **[ForkTheSource: AI Evidence](https://github.com/CASI-IFH-Lab/ForkTheSource-AI-Evidence)** | Turns a paper or project report into a source-linked claim–evidence map and a human verification worklist | The R1 test corpus with golden labels, then the R2 evaluation harness and release gates |

## 🧰 Toolbox

<p>
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/Tailwind_CSS-0F172A?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel">
  <img src="https://img.shields.io/badge/Google_Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets">
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code">
</p>

## 🧭 How I build

1. **AI drafts, evidence decides.** Every AI output links back to its source, and anything without support gets flagged.
2. **Guardrails are code, not prompts.** Readiness rules and checks are deterministic and covered by tests.
3. **People approve.** Nothing is sent, saved or committed without a human sign-off.
4. **Data stays safe.** Synthetic fixtures, no secrets in the repo, and personal data kept out of version control.

---

<p align="center"><sub>Thanks for stopping by. If you're hiring for AI automation or business systems, I'd love to talk.</sub></p>
