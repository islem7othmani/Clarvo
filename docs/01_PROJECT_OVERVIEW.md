# Project Overview

Dental Solutions SaaS Platform is a multi-tenant SaaS product for digital marketing management, analytics and AI-assisted decision support. The intended vision is a standalone product that reduces fragmented marketing and e-commerce work: teams can manage content, integrations, reports and recommendations in one tenant-aware workspace. Next: [Architecture and conventions](02_ARCHITECTURE_AND_CONVENTIONS.md).

## Client and validation environment

Dental Solutions is the first client and validation environment for the product. The product may initially serve this dental marketing and e-commerce context, but it must have an independent identity and must not be built as Dental Solutions-specific software. The long-term goal is a reusable standalone product for additional organizations.

## Problem being solved

The platform addresses fragmented digital marketing operations by bringing organization data, integrations, content workflows, analytics and AI recommendations into one controlled workspace. It also separates platform administration from tenant content and provides role-based access, tenant isolation and auditable operations.

The eight project objectives are represented as follows in the available brief:

| # | Objective |
|---|-----------|
| 1 | Centralize marketing and e-commerce management |
| 2 | Provide role-based, tenant-scoped access |
| 3 | Connect and monitor external marketing and e-commerce providers |
| 4 | Manage content through controlled approval workflows |
| 5 | Present dashboards, reports and basic KPIs |
| 6 | Provide AI-assisted analysis and recommendations with human approval |
| 7 | Secure credentials, data and operational activity |
| 8 | Create a reusable architecture for the standalone product |

The detailed wording of objectives beyond this available source was **TBD**.

## User roles

| Role | Responsibilities |
|---|---|
| Platform Operator | Creates, edits, activates and deactivates organizations; invites the first Owner; sees organization metadata and activity, not tenant content |
| Owner | Has full tenant control, manages users and delegated Administrator permissions, and has at least one active Owner per organization |
| Administrator | Performs tenant administration according to the permission set delegated by the Owner |
| Marketing Manager | Reviews and approves content, manages marketing operations and views permitted analytics |
| Content Creator | Creates drafts and submits content for review; cannot approve their own content except where the Owner exception applies |
| E-commerce Manager | Views and manages permitted e-commerce data and operations, such as Shopify products and inventory |
| TBD role 7 | Not defined in the available brief |
| TBD role 8 | Not defined in the available brief |
| TBD role 9 | Not defined in the available brief |

The exact nine-role brief was not available in the source document; it explicitly defined the six roles above and marked the remaining roles as TBD.

## Modules

| Module | Description | MVP status |
|---|---|---|
| Authentication and sessions | Invitation-only accounts, login/logout, password reset, verification and secure sessions | Core in MVP |
| Tenants, workspaces and RBAC | Organization lifecycle, tenant isolation, brand profile, invitations and role permissions | Core in MVP |
| Integrations and sync | Provider connection/disconnection, credentials, status, history import and scheduled synchronization | Core in MVP |
| Social and content | Connected channels, post creation, scheduling, approval workflow and social analytics | Core in MVP |
| AI assistants | Tenant-grounded analysis, recommendations and editable AI drafts | Core in MVP |
| Dashboards | Role-based sections, widgets, date ranges and data-freshness states | Core in MVP |
| Reports and exports | Report generation, scheduling and role-controlled PDF/CSV exports | Basic in MVP |
| Shopify | Sales analytics, products and inventory | Basic in MVP |
| SEO and advertising | GA4 traffic and Search Console SEO analytics; advertising is later | Basic in MVP |
| Email and CRM | Consent-based campaigns and tenant contact/lead management | Later release |
| Platform services | Notifications, audit trail, search, help and privacy operations | Basic in MVP |
| Infrastructure and quality | Environments, CI/CD, monitoring, backups, security, accessibility and documentation | Core in MVP |

## AI capabilities

The available source defines five named assistants and one additional AI capability:

1. Content Generator
2. Content Strategist
3. Performance Analyst
4. Business Advisor
5. Report Generator
6. SEO recommendations

All AI output must be grounded in the requesting tenant's data and presented as AI-generated. AI-generated content can create a draft only; it must pass normal review and approval before publication. External-platform actions require employee approval. There is no chatbot in the MVP.

AI features can be disabled with a feature flag if there is no approved AI budget. Prompts must not contain another tenant's data and tenant data must not train or fine-tune shared models.

## Business model

The MVP has no billing, subscription or payment features. Access is controlled by invitations and organization activation. Architecture should be prepared for future billing, but no payment SDK, billing table or billing route belongs in the MVP.

## Glossary

| Term | Meaning |
|---|---|
| Tenant | An organization whose users, data and integrations are isolated from every other organization |
| Workspace | A tenant's operational environment, including its brand profile and modules |
| Organization | The tenant entity managed by the Platform Operator |
| Connector | A replaceable integration adapter for an external provider |
| Invitation | A single-use, email-bound, organization-bound and role-bound account creation link |
| RBAC | Role-based access control enforced in the backend with default deny |
| MVP | The first release scope; items marked R4 or later are not required for MVP acceptance |
| Core in MVP | Required foundational or primary MVP capability |
| Basic in MVP | Required MVP capability with a basic implementation |
| Later release | Functionality excluded from MVP acceptance |
| Human in the loop | Employee review and approval are mandatory before AI content or recommendations trigger publication or external actions |
