<h1 align="center">Hi, I’m Prasanth Mohan 👋</h1>

<p align="center">
  <a href="https://prasanthmohan310595.github.io/">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2800&pause=900&color=A78BFA&center=true&vCenter=true&width=640&lines=Lead+SDET+%C2%B7+10+years+in+test+automation;3+AI+agents+built+from+scratch;RAG+%2B+MCP+into+Jira%2C+GitHub+and+Notion;Playwright+frameworks+from+an+empty+repo;I+build+what+makes+shipping+feel+safe." alt="Lead SDET · 3 AI agents built from scratch · RAG + MCP · Playwright frameworks from an empty repo">
  </a>
</p>

<p align="center">
  <a href="https://prasanthmohan310595.github.io/"><img src="https://img.shields.io/badge/Portfolio-prasanthmohan310595.github.io-8b5cf6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/prasanth-mohan-080556115/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:prasanthmohan310595@gmail.com"><img src="https://img.shields.io/badge/Email-Get_in_touch-10b981?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

I’m a **Lead SDET** from Tamil Nadu, India, with ten years in test automation. I build **AI agents for QA**, grounded with RAG and wired into Jira, GitHub and Notion through MCP. I also design **Playwright frameworks from scratch**, and keep production quiet with monitoring and support processes that hold.

```yaml
role:      Lead SDET · AI agents for QA · Salesforce CPQ automation
built:     rag-context-layer · sdet-bug-coverage · jira-notion-release   # from scratch
supports:  the team's shared agent library (planner → author → reviewer → runner)
ai_hosts:  Claude Code · GitHub Copilot · Gemini CLI · Antigravity
shipping:  Playwright + TypeScript, API-first setup, mocked UI + API platforms
also:      part-time SDE: MEAN + .NET services, GCP (GKE, Pub/Sub), Slack alerting
open_to:   roles · freelance automation · AI-for-QA · small-business websites
```

## 📈 Impact

| Result | How |
|---|---|
| ⚡ **−88% runtime** | Legacy invoice notifier refactored with AI agents: 3 h → 20 min, memory leaks gone |
| 🤖 **3 AI agents from scratch** | A RAG context layer, a bug-coverage auditor and a release-bulletin agent |
| 🧩 **4 AI coding hosts** | My bug-coverage agent runs in Claude Code, GitHub Copilot, Gemini CLI and Antigravity |
| 🧪 **0 leaked P1–P3 defects** | Regression, smoke and E2E suites reviewed and tracked in Xray |
| 🛟 **500+ production issues** | Owned L2 support for three markets from zero process, ~8 h average resolution |
| ✅ **100% SLA** | Through Hypercare, with zero leaked or escalated issues |
| 🔔 **4 proactive alerts** | PowerShell and .NET monitors that email or Slack the right people when files, jobs or invoices fail |
| 🏆 **2× Spot Award** | Including one for “a better shift-left for a faster delivery” |

## 🤖 AI agents

**Built from scratch by me**

| Agent | Status | What it does |
|---|---|---|
| **`rag-context-layer`** | In team use | Salesforce org and sandbox data embedded with OpenAI into Pinecone, retrieved through LangChain and answered by Claude or Gemini. The team’s `salesforce-helper` agent calls it, so sessions start from the latest org state instead of reloading data. |
| **`sdet-bug-coverage`** | Shipped to the QA team | Plain English → JQL → Jira bugs, then reads the in-scope Playwright suite via GitHub MCP. Classifies each bug as covered, weak, missing or not automatable, and outputs a report plus a patch validated with `git apply --check`. Strictly read-only. |
| **`jira-notion-release`** | Personal tool, not shipped | Turns Jira release tickets and Notion test evidence (official Notion MCP over OAuth) into a stakeholder-friendly weekly bulletin. Key frames come from evidence videos via a sandboxed headless-Playwright script. |

**Team agent library: I use it daily and help support it**

Built and led by my teammates. I use these agents in my day-to-day automation work and supported their build-out with testing and feedback. My `sdet-bug-coverage` agent ships as part of the same library.

`sdet-planner` · `feature-test-planner` · `sdet-author` · `sdet-reviewer` · `sdet-runner` · `sdet-explorer` · `salesforce-helper` · `salesforce-planner` · `salesforce-developer`

> Architecture and outcomes only. Internal code, data and system names stay private. Step-by-step walkthroughs are on my [portfolio](https://prasanthmohan310595.github.io/#ai).

## 📚 Case studies, AI first

- **AI · Modernisation: −88% runtime.** A dockerised shell-based invoice notifier was slow, leaking memory and broke when a third party changed its FTP flow. I refactored it with AI agents into a Python cronjob on GCP: 3 h → 20 min.
- **AI · Greenfield MVP: one engineer, end to end.** I was the sole automation engineer on a new client programme. I built the Playwright + TypeScript framework from scratch, used Claude Code with Claude Opus for the complex payroll file validation, and set up Azure Pipelines CI/CD.
- **AI · Adoption: model choice by evidence.** I compared Claude, OpenAI GPT and Gemini on our own automation tasks for reasoning versus cost, built the RAG layer to stop token burn, and added Gemini Code Assist to PR review.
- **Playwright · Salesforce CPQ: from an empty repo.** I designed the framework, led the move to API-first setup and built mocked UI and API platforms with `@ng-apimock`. It covers 3 markets × desktop, tablet and mobile.
- **Operations · L2 support and alerting: 100% SLA.** I set up L2 support for three markets from zero, plus four alerts so failures reach the right people first:
  1. **Monthly statement receipt:** PowerShell on the Windows FTP server, scheduled by Task Scheduler, emails the team when monthly statements haven’t arrived.
  2. **Daily transaction files:** a scheduled PowerShell script on the same server posts a Slack alert when the day’s files are missing.
  3. **Weekly billing job:** PowerShell checks the weekly billing run’s completion status on a Windows server and alerts Slack.
  4. **Invoice failure alerts, a mini L3 desk:** built into the .NET invoicing service. It catches invoice-submission and invoice-generation failures and posts rich Slack Block Kit alerts. The invoicing team’s firefighters act on each one from the channel.

## 🗂️ Public work: AI and Playwright first

Most of my Playwright and AI work lives in private company repositories, so the case studies above tell that story. These are the pieces you can open and read.

| Project | What it shows |
|---|---|
| 🤖 [**vibium**](https://github.com/prasanthmohan310595/vibium) · 2026 | Browser automation with an **MCP server** so Claude can drive a real browser from natural language, plus Node.js scripts and a REPL. Jest suite, and GitHub Actions that run only the changed tests on PRs |
| 🎭 [**MyPlayWrightProject**](https://github.com/prasanthmohan310595/MyPlayWrightProject) · 2022 → now | My first public Playwright + TypeScript tests. Since then: enterprise frameworks from an empty repo, API-first setup, mocked platforms, and headless Playwright inside my AI agents |
| ★ [**Sri Prasanna Agasthiya Nadi**](https://shriagasthiyanadi.com/) | Client website I built and launched, on a custom domain hosted on Cloudflare |

<details>
<summary><b>Earlier foundations, 2019–2021</b>: Selenium · Cucumber · Cypress · OWASP ZAP · Docker (6 repos)</summary>
<br>

| Year | Project | What it shows |
|---|---|---|
| 2021 | [MyLocalDynamicGrid](https://github.com/prasanthmohan310595/MyLocalDynamicGrid) | Selenium Grid 4 dynamic grid with Docker Compose |
| 2021 | [MyBDDProject](https://github.com/prasanthmohan310595/MyBDDProject) | Selenium + Cucumber-JVM, wired to Jenkins, Azure Pipelines and GitHub Actions |
| 2021 | [CypressPOC](https://github.com/prasanthmohan310595/CypressPOC) | Page-object Cypress suite in its own Docker image |
| 2021 | [PetClinicWithCypress](https://github.com/prasanthmohan310595/PetClinicWithCypress) | Cypress against a Spring Boot app, plus a JMeter plan |
| 2020 | [ZapAutoJava](https://github.com/prasanthmohan310595/ZapAutoJava) | Selenium proxied through the OWASP ZAP API for DAST scans |
| 2019 | [ZapAuto-Ruby](https://github.com/prasanthmohan310595/ZapAuto-Ruby) | ZAP security scans as a CI/CD step with Ruby and Cucumber |

</details>

## 🧰 Toolkit

**AI & agents**<br>
<img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Code">
<img src="https://img.shields.io/badge/GitHub_Copilot-000000?style=flat-square&logo=githubcopilot&logoColor=white" alt="GitHub Copilot">
<img src="https://img.shields.io/badge/Gemini_CLI-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini CLI">
<img src="https://img.shields.io/badge/Antigravity-4285F4?style=flat-square&logo=google&logoColor=white" alt="Antigravity">
<img src="https://img.shields.io/badge/MCP-6E56CF?style=flat-square&logoColor=white" alt="MCP">
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain">
<img src="https://img.shields.io/badge/Pinecone-000000?style=flat-square&logoColor=white" alt="Pinecone">
<img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude">
<img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI">
<img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini">
<img src="https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white" alt="Jira">
<img src="https://img.shields.io/badge/Notion-000000?style=flat-square&logo=notion&logoColor=white" alt="Notion">

**Test automation**<br>
<img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright">
<img src="https://img.shields.io/badge/API--first_testing-2EAD33?style=flat-square&logoColor=white" alt="API-first testing">
<img src="https://img.shields.io/badge/@ng--apimock-5A6B7B?style=flat-square&logoColor=white" alt="@ng-apimock">
<img src="https://img.shields.io/badge/Xray-0052CC?style=flat-square&logoColor=white" alt="Xray">
<img src="https://img.shields.io/badge/Salesforce_CPQ-00A1E0?style=flat-square&logo=salesforce&logoColor=white" alt="Salesforce CPQ">
<br><sub>Also: Selenium · Cypress · Cucumber · TestNG · REST Assured · JMeter · OWASP ZAP</sub>

**Languages**<br>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
<img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#">
<img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white" alt="PowerShell">
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="SQL">

**Cloud, DevOps & monitoring**<br>
<img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Google Cloud">
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes">
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
<img src="https://img.shields.io/badge/Azure_Pipelines-0078D7?style=flat-square&logo=azurepipelines&logoColor=white" alt="Azure Pipelines">
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
<img src="https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white" alt="Jenkins">
<img src="https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white" alt="GitLab CI">
<img src="https://img.shields.io/badge/Slack_alerts-4A154B?style=flat-square&logoColor=white" alt="Slack alerts">
<img src="https://img.shields.io/badge/Task_Scheduler-0078D4?style=flat-square&logoColor=white" alt="Windows Task Scheduler">
<img src="https://img.shields.io/badge/MEAN_stack-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MEAN stack">

## 🛤️ Career

**Lead SDET**, ValueLabs (2022 – now) · **Quality Engineer 3**, Walmart Global Tech (2022) · **Software Engineer in QA**, MatrixCare (2019 – 22) · **Test Engineer**, BNP Paribas ISPL (2019) · **Programmer Analyst in Test**, Cognizant (2016 – 19)

## 🤝 Work with me

- **AI agents for QA teams:** RAG over your environments, MCP / tool-calling into Jira, GitHub and Notion, read-only guardrails by default
- **Test automation from zero:** Playwright + TypeScript, API-first setup, mocks, CI/CD
- **Reliability & alerting:** scheduled health checks, Slack and email alerts with context, flaky-test and pipeline fixes
- **Websites for small businesses:** design, build, domain and Cloudflare hosting

<p align="center"><a href="https://prasanthmohan310595.github.io/"><b>→ See the full portfolio</b></a> &nbsp;·&nbsp; <a href="mailto:prasanthmohan310595@gmail.com"><b>prasanthmohan310595@gmail.com</b></a></p>