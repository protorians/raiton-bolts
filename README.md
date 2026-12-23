# Raiton Bolts — specification programme

**English** | [Français](./README.fr.md)

**Target framework**: Raiton `6.23.2-beta.51`  
**Scope**: 29 Bolt and Kit folders, each with a SpecKit spec, a quality checklist and a programme index.  
**Nature**: specifications only; no implementation code lives in this repository.

## Why this programme

The analysis of the Raiton ecosystem identifies three strategic gaps: an AI and agent runtime, a cryptographic and compliance vault, and assemblable domain kits. This repository materialises the proposed **Bolts** and **Kits** that close those gaps, while keeping the existing Raiton building blocks (MCP, AI debug, schema-first contracts, events/queues, auth, crypto, ORM-agnostic, observability) as the shared foundation.

The flagship pair is **`@raiton/agents` + `@raiton/vault`**; **`@raiton/ai`** is the immediate prerequisite of the agent runtime.

## Branding

Raiton Bolts is the home of the Bolt ecosystem:

- **Bolt** — a horizontal, reusable Raiton package (`@raiton/ai`, `@raiton/auth`, `@raiton/vault`, …).
- **Kit** — a vertical assembly of Bolts for one domain (`@raiton/kit-commerce`, …).

The code keeps `defineModule`, `@Module`, `*.module.ts`, `MODULE_*` and the `raiton module` command for compatibility. In product documentation, these units are called **Bolts**. See the [branding and nomenclature](https://protorians.github.io/raiton.docs/en/docs/6.x/branding/) page.

## Map

### AI & Agents


| Bolt / Kit                                            | Role          | Priority | Wave                           | Spec                                                            |
| ------------------------------------------------- | ------------- | -------- | ------------------------------ | --------------------------------------------------------------- |
| [`@raiton/ai`](raiton-ai/README.md)               | AI gateway    | P0       | Wave 1 — Agent-native          | [spec](raiton-ai/specs/001-ai-foundation/spec.md)               |
| [`@raiton/agents`](raiton-agents/README.md)       | Agent runtime | P0       | Wave 1 — Agent-native          | [spec](raiton-agents/specs/001-agents-foundation/spec.md)       |
| [`@raiton/knowledge`](raiton-knowledge/README.md) | RAG & memory  | P1       | Wave 3 — Adoption & production | [spec](raiton-knowledge/specs/001-knowledge-foundation/spec.md) |


### Trust, Crypto & Compliance


| Bolt / Kit                                              | Role                  | Priority | Wave                       | Spec                                                              |
| --------------------------------------------------- | --------------------- | -------- | -------------------------- | ----------------------------------------------------------------- |
| [`@raiton/vault`](raiton-vault/README.md)           | Cryptographic vault   | P0       | Wave 2 — Trust             | [spec](raiton-vault/specs/001-vault-foundation/spec.md)           |
| [`@raiton/trust`](raiton-trust/README.md)           | Digital trust         | P2       | Wave 2 — Trust (extension) | [spec](raiton-trust/specs/001-trust-foundation/spec.md)           |
| [`@raiton/compliance`](raiton-compliance/README.md) | Executable compliance | P1       | Wave 2 — Trust             | [spec](raiton-compliance/specs/001-compliance-foundation/spec.md) |


### Application Services & DX


| Bolt / Kit                                                  | Role                     | Priority | Wave                                 | Spec                                                                  |
| ------------------------------------------------------- | ------------------------ | -------- | ------------------------------------ | --------------------------------------------------------------------- |
| [`@raiton/notify`](raiton-notify/README.md)             | Notifications            | P1       | Wave 3 — Adoption & production       | [spec](raiton-notify/specs/001-notify-foundation/spec.md)             |
| [`@raiton/storage`](raiton-storage/README.md)           | Files & media            | P1       | Wave 3 — Adoption & production       | [spec](raiton-storage/specs/001-storage-foundation/spec.md)           |
| [`@raiton/studio`](raiton-studio/README.md)             | Back office & DX         | P1       | Wave 3 — Adoption & production       | [spec](raiton-studio/specs/001-studio-foundation/spec.md)             |
| [`@raiton/payments`](raiton-payments/README.md)         | Payments & subscriptions | P2       | Wave 3 — Adoption & production       | [spec](raiton-payments/specs/001-payments-foundation/spec.md)         |
| [`@raiton/workflow`](raiton-workflow/README.md)         | Durable workflows        | P2       | Wave 3 — Adoption & production       | [spec](raiton-workflow/specs/001-workflow-foundation/spec.md)         |
| [`@raiton/search`](raiton-search/README.md)             | Search                   | P2       | Wave 3 — Adoption & production       | [spec](raiton-search/specs/001-search-foundation/spec.md)             |
| [`@raiton/webhooks`](raiton-webhooks/README.md)         | Webhooks                 | P2       | Wave 3 — Adoption & production       | [spec](raiton-webhooks/specs/001-webhooks-foundation/spec.md)         |
| [`@raiton/flags`](raiton-flags/README.md)               | Feature flags            | P2       | Wave 3 — Adoption & production       | [spec](raiton-flags/specs/001-flags-foundation/spec.md)               |
| [`@raiton/integrations`](raiton-integrations/README.md) | Integrations             | P2       | Wave 3 — Adoption & production       | [spec](raiton-integrations/specs/001-integrations-foundation/spec.md) |
| [`@raiton/gateway`](raiton-gateway/README.md)           | Service gateway          | P1       | Wave 3 — Adoption & production       | [spec](raiton-gateway/specs/001-gateway-foundation/spec.md)           |
| [`@raiton/i18n`](raiton-i18n/README.md)                 | Internationalization     | P3       | Wave 4 — Ecosystem & verticalization | [spec](raiton-i18n/specs/001-i18n-foundation/spec.md)                 |
| [`@raiton/analytics`](raiton-analytics/README.md)       | Analytics                | P3       | Wave 4 — Ecosystem & verticalization | [spec](raiton-analytics/specs/001-analytics-foundation/spec.md)       |
| [`@raiton/testing`](raiton-testing/README.md)           | Testing kit              | P3       | Wave 4 — Ecosystem & verticalization | [spec](raiton-testing/specs/001-testing-foundation/spec.md)           |
| [`@raiton/realtime`](raiton-realtime/README.md)         | Realtime                 | P3       | Wave 4 — Ecosystem & verticalization | [spec](raiton-realtime/specs/001-realtime-foundation/spec.md)         |


### Domain Kits


| Bolt / Kit                                                      | Role           | Priority   | Wave                                 | Spec                                                                      |
| ----------------------------------------------------------- | -------------- | ---------- | ------------------------------------ | ------------------------------------------------------------------------- |
| [`@raiton/kit-commerce`](raiton-kit-commerce/README.md)     | Commerce kit   | P3 — pilot | Wave 4 — Verticalization (pilot kit) | [spec](raiton-kit-commerce/specs/001-kit-commerce-foundation/spec.md)     |
| [`@raiton/kit-fintech`](raiton-kit-fintech/README.md)       | Fintech kit    | P3         | Wave 4 — Verticalization             | [spec](raiton-kit-fintech/specs/001-kit-fintech-foundation/spec.md)       |
| [`@raiton/kit-healthcare`](raiton-kit-healthcare/README.md) | Healthcare kit | P3         | Wave 4 — Verticalization             | [spec](raiton-kit-healthcare/specs/001-kit-healthcare-foundation/spec.md) |
| [`@raiton/kit-education`](raiton-kit-education/README.md)   | Education kit  | P3         | Wave 4 — Verticalization             | [spec](raiton-kit-education/specs/001-kit-education-foundation/spec.md)   |
| [`@raiton/kit-logistics`](raiton-kit-logistics/README.md)   | Logistics kit  | P3         | Wave 4 — Verticalization             | [spec](raiton-kit-logistics/specs/001-kit-logistics-foundation/spec.md)   |
| [`@raiton/kit-booking`](raiton-kit-booking/README.md)       | Booking kit    | P3         | Wave 4 — Verticalization             | [spec](raiton-kit-booking/specs/001-kit-booking-foundation/spec.md)       |
| [`@raiton/kit-crm`](raiton-kit-crm/README.md)               | CRM kit        | P3         | Wave 4 — Verticalization             | [spec](raiton-kit-crm/specs/001-kit-crm-foundation/spec.md)               |
| [`@raiton/kit-helpdesk`](raiton-kit-helpdesk/README.md)     | Helpdesk kit   | P3         | Wave 4 — Verticalization             | [spec](raiton-kit-helpdesk/specs/001-kit-helpdesk-foundation/spec.md)     |
| [`@raiton/kit-cms`](raiton-kit-cms/README.md)               | CMS kit        | P3         | Wave 4 — Verticalization             | [spec](raiton-kit-cms/specs/001-kit-cms-foundation/spec.md)               |


## Delivery waves


| Wave                            | Goal                                       | Bolts / Kits                                                                                                                                                                                           |
| ------------------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 — Agent-native                | Prove the differentiating positioning      | `@raiton/ai`, `@raiton/agents`                                                                                                                                                                    |
| 2 — Trust                       | Unlock regulated markets                   | `@raiton/vault`, `@raiton/compliance`, then `@raiton/trust`                                                                                                                                       |
| 3 — Adoption & production       | Cover universal needs and DX               | `@raiton/knowledge`, `@raiton/notify`, `@raiton/storage`, `@raiton/studio`, `@raiton/payments`, `@raiton/workflow`, `@raiton/search`, `@raiton/webhooks`, `@raiton/flags`, `@raiton/integrations`, `@raiton/gateway` |
| 4 — Ecosystem & verticalization | Finish the platform and ship one pilot kit | `@raiton/i18n`, `@raiton/analytics`, `@raiton/testing`, `@raiton/realtime`, `@raiton/kit-*`                                                                                                       |


> **Detailed creation order**: dependencies, critical paths, parallel tracks and exit gates in [`ROADMAP.md`](./ROADMAP.md). Summary: `ai → agents → vault → compliance → i18n → storage → notify → knowledge → studio → workflow → trust → payments → search → webhooks → flags → integrations → gateway → analytics → realtime → testing → kit-commerce → kit-fintech → kit-healthcare → kit-logistics → kit-booking → kit-education → kit-crm → kit-helpdesk → kit-cms`.

## Conventions

- Every Bolt and Kit follows the **"Raiton Bolt 2026"** standard: toggleable capabilities, adapter contract, schema-first contracts, REST/GraphQL/MCP, CQRS/events/queues/outbox, CLI, Studio resources, vault/compliance/AI hooks, EN/FR docs and tests.
- Every spec is written with the SpecKit template from `raiton-auth`: independently testable and prioritised stories, functional requirements, entities, success criteria, assumptions and a quality checklist.
- Bolts never reimplement MCP, events, queues, contracts, auth or crypto primitives: they consume them.
- Every Bolt exposes its plugin, controllers, jobs, CQRS/GraphQL handlers, MCP tools and other mountable artefacts through the **Artifact Bridge** (`"raiton": { "artifacts": "./source/artifacts.ts" }`). Consumers never mount a Bolt by hand. Mountable artefacts (controllers, CQRS handlers, GraphQL resolvers, MCP servers, schedulers and queue processors) are `@Hookable()` so applications can observe them with `@HookFor(...)` artifact hooks. Details in [`AGENTS.md`](./AGENTS.md#artifact-bridge).
- Domain kits assemble the generic Bolts; they do not fork them.
- No Bolt or Kit starts without a validated spec, plan, public contracts and derived tasks.
- **Documentation languages**: public documentation is bilingual English + French, **English by default**. `README.md` and `docs/*.md` are English; `README.fr.md` and `docs/*.fr.md` are the French translations. Details in [`AGENTS.md`](./AGENTS.md#langues-de-la-documentation).
- **Dependency isolation**: this repository is not a workspace. Each Bolt or Kit declares its `@raiton/*` dependencies by SemVer version published on npmjs. `workspace:*`, `file:`, `link:`, `portal:`, relative paths, Git links and `npm link`/`bun link` are forbidden. Details and checklist in [`AGENTS.md`](./AGENTS.md).

