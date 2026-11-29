# All-in-One Business Management Platform

> A multi-tenant SaaS for digital marketing management, business analytics and AI-powered decision support.

**Status:** Pre-development, project brief v0.1 (November 2026)
**First client:** Dental Solutions (real-world validation environment)
**Project name:** TBD (final product name not yet defined)

---

## Start here: `/docs`

**New to the project? Read the `/docs` folder before touching any code.** Read the files in this order:

| # | File | What you will learn |
|---|------|---------------------|
| 1 | [`docs/01_PROJECT_OVERVIEW.md`](docs/01_PROJECT_OVERVIEW.md) | What the product is, who it is for, the problem, objectives, roles, modules, AI capabilities, glossary |
| 2 | [`docs/02_ARCHITECTURE_AND_CONVENTIONS.md`](docs/02_ARCHITECTURE_AND_CONVENTIONS.md) | Multi-tenant model, layers, integrations, non-functional requirements, contributor rules, open technical decisions |
| 3 | [`docs/03_REQUIREMENTS_AND_TASKS.md`](docs/03_REQUIREMENTS_AND_TASKS.md) | MVP requirements (FR/NFR IDs), task checklists by phase, acceptance criteria, out-of-scope list |

The original client brief is kept in `docs/source/Project_Brief.pdf`.

---

## What is this?

One workspace where a company can plan marketing activities, monitor results, analyze performance, collaborate, and get AI-generated insights and recommendations, instead of jumping between disconnected tools (social media, website analytics, SEO, online store, email, advertising).

It starts as a tool for Dental Solutions and is designed to grow into a standalone product that can serve other companies across industries and countries.

## MVP at a glance

The MVP-first strategy delivers a functional first version, validates it in real workflows, then expands. The provisional target is **2-3 months** (depends on final scope, resources, technical feasibility and third-party integration requirements).

**Proposed MVP scope**

- User registration and authentication
- Company workspace creation
- Employee invitations and role-based access
- Centralized dashboard
- Initial social media integrations
- Shopify integration
- Google Analytics 4 integration
- Google Search Console integration
- Basic marketing planning and campaigns
- AI performance analysis and recommendations
- Basic reports and KPI visualization
- Secure integration and workspace management

**Not in the MVP:** email marketing, competitor analysis, CRM, advertising management, advanced scheduling/publishing, billing and subscriptions, additional languages, conversational chatbot.

> The MVP scope is a proposal. Final scope is agreed jointly with Dental Solutions after the technical feasibility analysis.

## Non-negotiable principles

1. **Tenant isolation is mandatory.** One company's data must never be reachable by another without explicit authorization.
2. **Humans stay in control.** AI-generated actions that affect external platforms require employee review and approval first.
3. **Integrations are replaceable.** Every external service sits behind a modular connector, since API policies and costs can change.
4. **Credentials are secured.** API keys and integration credentials are never stored in plain text.
5. **Cost-aware by default.** Prefer open source, free tiers, affordable hosting and efficient AI usage.
6. **Layers stay separate.** Presentation, business logic and integrations are kept apart.

## Tech stack

**TBD.** The technology stack, hosting, database architecture and deployment infrastructure are decided during technical design. Once decided, they are recorded in the decisions table in [`docs/02_ARCHITECTURE_AND_CONVENTIONS.md`](docs/02_ARCHITECTURE_AND_CONVENTIONS.md) and summarized here.

## Getting started

Setup instructions will be added once the technology stack is chosen.

```
# TBD: install, configure, run, test
```

## Working on this repo

- Before starting any task, read `/docs`.
- Pick work from [`docs/03_REQUIREMENTS_AND_TASKS.md`](docs/03_REQUIREMENTS_AND_TASKS.md) and reference the requirement ID (e.g. `FR-004`) in your commits and pull requests.
- After finishing a task, update its status and checklist in that file.
- When a technical decision is made, update the decisions table in `02_ARCHITECTURE_AND_CONVENTIONS.md`.
- Do not bypass tenant isolation, and do not call an external service outside its connector interface.

## Roadmap

1. Technical discovery and feasibility
2. MVP prioritization and scope agreement
3. UI/UX design and client approval
4. Development and integrations
5. MVP validation at Dental Solutions

## Project ownership

| Area | Owner |
|------|-------|
| Technical analysis, architecture, stack, development, security, testing, deployment | Developer |
| Business priorities, requirements, UI/UX approval, MVP validation | Dental Solutions |
| MVP priorities, major scope changes, major product decisions | Shared |

## License

TBD
