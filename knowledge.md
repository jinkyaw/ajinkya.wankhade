# AjinkyaGPT knowledge base

<!--
This file powers the "Ask AjinkyaGPT" tab on the site.
Each entry starts with "## " and the question as it appears on a chip.
  keywords: words or phrases that route a typed question to this entry
  chip:     yes  -> shown as a suggested question
Everything after those lines is the answer (light markdown: **bold**, [links](url), "- " lists).
Edit this file to change what the bot says. No rebuild needed.
-->

## Who is Ajinkya?
keywords: who, about, intro, introduce, summary, yourself, tell me, background, overview
chip: yes

Ajinkya Wankhade is a **Staff Software Engineer** in Pune, India, with **13+ years** of experience. He builds AI platforms that real teams use in production, not demos.

Most recently he owned the **MCP tool server and multi-tenant access layer** behind a conversational AI platform serving **10K+ users across 25+ tenants** and **100K+ agent queries a week**. Before that came a decade of frontend and full-stack work, which is why he cares about the last mile: an agent is only useful if the product around it is fast, safe and trustworthy.

## What did he build at Pattern?
keywords: pattern, mcp, fastmcp, tool server, registry, platform, conversational, built, current, recent, last job, scale, users, tenants, queries
chip: yes

At Pattern (2021–2026) he owned the **Python FastMCP tool server**: the central tool registry every AI agent on the platform calls.

- **Scale:** 10K+ users, 25+ tenants, 100K+ agent queries a week
- **Outcome:** internal teams and brands get sales, history and forecast answers in chat instead of cross-checking Excel against the app
- **Agent-to-UI path:** Hono and Vercel AI SDK with SSE streaming, an Express BFF and React Router, returning chart-ready payloads

## How does he keep tenant data isolated?
keywords: security, secure, isolation, isolated, tenant, multi-tenant, multitenant, access, auth, authorization, permissions, privilege, scope, credentials, data leak
chip: yes

An agent acting for one customer must never read another customer's data. He built:

- **Per-request sessions** with caller-specific credentials
- **Privilege checks** on every call
- **Organization- and partner-scoped access**

The design choice: isolation is enforced by the platform on every request, rather than trusted to each individual tool.

## How does he test and evaluate AI agents?
keywords: test, testing, eval, evals, evaluation, quality, reliability, reliable, stub, offline, ci, regression, hallucination
chip: yes

He added **stub-provider support** so agents can be built and evaluated offline: repeatable, cheap test runs without calling live models.

He treats evals as an engineering layer, not an afterthought: a living dataset of real scenarios, task-level success criteria and automated regression checks before releases. His next open-source project, **ModelGauge**, is about exactly this.

## Has he led teams or worked across teams?
keywords: lead, leader, leadership, led, team, teams, mentor, mentored, mentoring, staff, cross-team, influence, conventions, architecture, monorepo, frontend platform
chip: yes

Yes. At Pattern he owned the **frontend architecture** for a pnpm monorepo of React/TypeScript apps and set **conventions adopted by 20+ engineers** across teams. He has **mentored 7+ engineers** and owned code review and release quality.

He also shipped a predictive analytics tool that helped grow **daily users from 50K to 100K**.

## What's his tech stack?
keywords: stack, tech, technology, technologies, skills, languages, tools, python, typescript, react, node, go, golang, aws, kubernetes, frameworks
chip: yes

- **AI:** MCP / FastMCP, tool calling, Vercel AI SDK, SSE streaming, agent evaluation
- **Languages:** TypeScript, JavaScript, Python
- **Backend:** Node.js, Hono, Express, FastAPI, Django, PostgreSQL, MongoDB
- **Frontend:** React, Next.js, React Router, Redux, pnpm monorepos
- **Learning now:** Go, AWS, Kubernetes, LLM serving

## What's his career path?
keywords: career, experience, history, roles, jobs, worked, companies, globant, resume, cv, years, path, timeline
chip: no

- **2021–2026:** Staff Software Engineer, Pattern (AI platform, MCP tooling, multi-tenant access, frontend architecture)
- **2017–2021:** Senior Software Engineer, Globant (invoicing, international payments and corporate cards for a European digital bank; "Star Performer" and "Pat on the Back" awards)
- **2015–2017:** Senior Software Engineer, YuktaMedia and Innoway
- **2013–2015:** Web Developer at Arsys, Application Support at CMC

## What is he building right now?
keywords: building, projects, project, open source, side project, github, portfolio, now, currently, supportops, copilot, gateway, modelgauge, rag
chip: yes

Three open-source projects, each shipping with tests, an eval suite, a design note and a README that states its limits:

- **SupportOps Copilot** (starting Dec 2026): cited, streamed answers over a knowledge base, with human approval before any action
- **LLM gateway in Go** (planned): OpenAI-compatible, with per-tenant keys, budgets, rate limits and a usage ledger
- **ModelGauge** (planned): eval and release tooling with versioned datasets, retrieval metrics and a CI gate

Follow along on [GitHub](https://github.com/jinkyaw).

## What roles is he looking for?
keywords: looking, roles, role, job, hire, hiring, available, availability, open to, position, opportunity, relocate, remote, location, notice, fde, forward deployed
chip: yes

He's open to **Staff-level AI Engineer, Forward Deployed Engineer and AI Platform** roles. He's based in Pune, India, and open to hybrid and remote roles.

The fastest way to reach him is [email](mailto:ajinkyawankhade90@gmail.com).

## Why should we hire him?
keywords: why, hire him, convince, strengths, strength, unique, different, stand out, fit, value
chip: no

Three things, all from production work:

- He has run AI agents **in production at scale** (100K+ queries a week), not just in notebooks
- He knows the unglamorous parts that make agents safe: **tenant isolation, permissions, evals**
- A decade of frontend and full-stack work means he can own the **whole path from agent to screen**

## How do I contact him?
keywords: contact, email, reach, talk, call, connect, linkedin, message, phone, get in touch
chip: yes

- **Email:** [ajinkyawankhade90@gmail.com](mailto:ajinkyawankhade90@gmail.com) (fastest)
- **LinkedIn:** [ajinkya-wankhade90](https://www.linkedin.com/in/ajinkya-wankhade90)
- **GitHub:** [jinkyaw](https://github.com/jinkyaw)

## Is this a real AI?
keywords: real ai, are you ai, llm, gpt, chatgpt, model, how does this work, how do you work, bot, prototype, fake
chip: yes

Honest answer: **not yet.** This is a prototype. Answers come from Ajinkya's notes in [knowledge.md](https://github.com/jinkyaw/ajinkya.wankhade/blob/master/knowledge.md), matched to your question and streamed like a chatbot.

The next version will be a real **LLM with retrieval (RAG)** over the same file, with citations, behind a small serverless API.

## fallback
keywords:
chip: no

I don't have a good answer for that one yet. Try one of the suggested questions, or ask Ajinkya directly at [ajinkyawankhade90@gmail.com](mailto:ajinkyawankhade90@gmail.com).
