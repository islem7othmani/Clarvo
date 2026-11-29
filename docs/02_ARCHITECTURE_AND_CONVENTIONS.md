# Architecture and Conventions

This document defines the tenant model, architectural boundaries, integration approach and contributor rules for the platform. It keeps the implementation independent of the Dental Solutions tenant and provides the technical guardrails for a standalone SaaS product. Next: [Requirements and tasks](03_REQUIREMENTS_AND_TASKS.md).

## Multi-tenant model

Each company operates in an isolated workspace. The brief defines the expected registration-to-daily-use flow as:

1. The Platform Operator creates or activates an organization.
2. The Operator sends the first Owner invitation.
3. The Owner accepts the invitation and verifies the account.
4. The Owner creates or assigns the workspace team and tenant roles.
5. Permitted users connect integrations and configure the tenant brand profile.
6. Data sync, content workflow, dashboards and reports run inside that tenant.

Public registration is disabled. Accounts exist only through invitations.

**Mandatory tenant isolation rule:** every tenant-owned record carries a tenant identifier, and every tenant query is scoped to the requesting tenant. Authorization must return 404 rather than expose a cross-tenant resource. This rule applies to API handlers, background jobs, integrations, reports, searches and AI prompts.

## Conceptual layers

| Layer | Responsibility | Separation principle |
|---|---|---|
| Presentation | Role-aware UI, responsive and accessible experiences, loading/empty/error states | UI must not enforce security or authorization alone |
| Business logic | Tenant operations, RBAC, content state, workflows, reports and AI orchestration | Authorization and tenant checks belong in backend services |
| Integration | OAuth/API adapters, sync jobs, retries, provider status and credential lifecycle | External provider details remain behind connector interfaces |
| Data and security | Tenant-scoped persistence, encrypted credentials, audit trails, sessions and backups | Security controls and tenant scoping are enforced independently of presentation |

Keep these layers separate. Business logic must not be moved into UI-only code, and provider-specific behavior must not leak into core modules.

## External integrations

The source identifies the initial MVP integrations as Buffer for social publishing, Shopify, Google Analytics 4 and Search Console. Google Workspace is also named as a provider that can be connected. Feature availability remains subject to API limits and provider policies.

| Category | Target | MVP status |
|---|---|---|
| Social publishing | Buffer and supported connected channels | Core in MVP |
| E-commerce | Shopify | Core in MVP |
| Web analytics | Google Analytics 4 | Core in MVP |
| SEO | Google Search Console | Core in MVP |
| Productivity | Google Workspace | Needs decision |
| Advertising | Meta Ads | Later release |
| Advertising | Google Ads | Later release |
| Email | Dedicated transactional email provider | Needs decision |
| CRM/e-mail | CRM and consent management | Later release |
| Competitor data | Paid or other competitor data source | Later release |
| Social inbox | Channel comments and messages | Later release |
| Promotions | Shopify promotions and discounts | Later release |
| Contact import | CSV contact import | Later release |
| Additional providers | TBD by the provider-capability matrix | TBD |

Every integration must use a modular, replaceable connector interface. A connector owns provider authentication, capability reporting and provider-specific mapping, while core services remain provider-independent. Provider rate limits, quotas, OAuth approval, channel support and plan access can change availability or require an MVP scope decision.

## Non-functional requirements

| Area | Requirement |
|---|---|
| Security | TLS 1.2 or newer, encrypted data at rest, private/non-public database access, least-privilege credentials, OWASP Top 10 protections and automatic critical dependency scanning |
| Performance and reliability | Dashboard p95 under 3 seconds with 12 months of data; standard API p95 under 500 ms excluding exports, AI and third-party calls; hourly sync with retry and failure reporting |
| Scalability and maintainability | Architecture must support the proposed 20 organizations, 300 users and 10 integrations per organization; strict typing and clear modular boundaries are required |
| Usability | Role-based UX, responsive and accessible interfaces, and WCAG 2.1 AA for core pages |
| Localization | English only in MVP, with the architecture prepared for French and Arabic |

## Branding and UX principles

The product has an independent brand identity and must not be visually or structurally tied to Dental Solutions. Use a premium, minimal product style. Brand direction, product name, logo, colors and typography remain client decisions until approved.

Organization-specific branding belongs in a tenant brand profile and must not redefine the standalone product identity.

## Cost-control rules

- Prefer open-source components and provider free tiers where they meet the requirements.
- Control AI inference and report it separately from core infrastructure.
- Queue AI work, enforce tenant rate limits and use a timeout and feature flag.
- Collect and review actual infrastructure, database, backup, storage, email and monitoring costs.
- Core platform costs and AI budgets must have separate approved ceilings.
- Feature availability must reflect API/provider limits rather than assuming unlimited provider access.

## Known risks

| Risk | Mitigation |
|---|---|
| Cross-tenant data exposure | Mandatory tenant-scoped data access, cross-tenant tests in CI and backend default-deny authorization |
| Provider API changes or approvals | Use connector interfaces, capability matrices and feasibility spikes; keep unsupported actions disabled |
| Provider quotas and sync failures | Honor limits, stagger hourly sync, retry transient failures and expose actionable status |
| Credential leakage | Encrypt provider credentials, keep them out of APIs/logs and use secret management |
| AI cost or quality risk | Separate AI budget, configurable model, queue/timeouts, per-tenant limits and feature flag |
| AI publication risk | AI output can create only drafts; publication requires the normal human approval workflow |
| Tenant data used for model training | Request-tenant-only prompts and disable fine-tuning/training on tenant data |
| Data loss or backup failure | Separate environments and storage, scheduled backups and restore drills |
| Architecture tied to one client | Keep an independent product identity and isolate Dental Solutions only as the first tenant |

## Contributor rules

- Never bypass tenant isolation or add an endpoint, job or AI prompt without tenant scoping.
- Never store credentials, passwords or secrets in plain text, source control or logs.
- Never allow AI output to publish or perform external-platform actions without employee approval.
- Ground AI results in the requesting tenant's stored data and label them as AI-generated.
- Wrap every external integration behind a replaceable connector interface.
- Enforce authorization in the backend with default deny; UI hiding is not security.
- Keep presentation, business logic, integration and data/security responsibilities separate.
- Use provider capability information to disable unsupported actions rather than failing silently.
- Emit audit entries for identity, permission, integration, content and administrative operations.
- Add permission and cross-tenant tests for every tenant-owned endpoint.
- Keep English as the MVP interface language and avoid localization choices that block later French/Arabic support.

## Technical decisions

| Decision | Status |
|---|---|
| Frontend framework | Next.js — selected in the available developer brief |
| Backend framework | NestJS — selected in the available developer brief |
| Database | PostgreSQL — selected in the available developer brief |
| Database access | Prisma — selected in the available developer brief |
| Hosting provider | TBD |
| Hosting project/domain structure | TBD |
| Sync frequency | Hourly for active integrations — selected; implementation schedule TBD |
| Sync staggering/jitter | TBD |
| AI hosting and model | TBD; AI budget pending |
| Email provider | TBD |
| Social provider scope | Buffer-supported publishing proposed; final scope Needs decision |
| Shopify app type and scopes | TBD |
| Google OAuth verification scope/timeline | TBD |
| Advertising providers and phase | Meta Ads and Google Ads proposed for later release; Needs decision |
| Competitor data approach | TBD |
| Backup retention | Proposed: 35 daily, 12 monthly; Needs decision |
| RPO/RTO | Proposed: 24 hours/8 hours; Needs decision |
| Capacity assumptions | Proposed: 20 organizations, 300 users, 10 integrations per organization; Needs decision |
| Supported browsers | TBD |
| Product name | TBD |
| Brand direction | TBD |
