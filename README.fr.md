# Raiton Bolts — programme de spécifications

[English](./README.md) | **Français**

**Framework cible** : Raiton `6.23.2-beta.51`  
**Périmètre** : 29 dossiers de Bolts et de Kits, chacun avec une spec SpecKit, une checklist de qualité et un index de programme.  
**Nature** : spécifications uniquement ; aucun code d'implémentation n'est présent dans ce dépôt.

## Pourquoi ce programme

L'analyse de l'écosystème Raiton identifie trois manques stratégiques : un runtime d'IA et d'agents, un coffre-fort cryptographique et de conformité, et des kits métier assemblables. Ce dépôt matérialise les **Bolts** et **Kits** proposés pour combler ces manques, en conservant les briques existantes de Raiton (MCP, debug IA, contrats schema-first, events/queues, auth, crypto, ORM-agnostique, observabilité) comme socle commun.

Le duo flagship est **`@raiton/agents` + `@raiton/vault`** ; **`@raiton/ai`** est le prérequis immédiat du runtime d'agents.

## Branding

Raiton Bolts est le foyer de l'écosystème Bolt :

- **Bolt** — un package Raiton horizontal et réutilisable (`@raiton/ai`, `@raiton/auth`, `@raiton/vault`, …).
- **Kit** — un assemblage vertical de Bolts pour un domaine (`@raiton/kit-commerce`, …).

Le code conserve `defineModule`, `@Module`, `*.module.ts`, `MODULE_*` et la commande `raiton module` pour rester compatible. Dans la documentation produit, ces unités s'appellent des **Bolts**. Voir la page [Branding et nomenclature](https://protorians.github.io/raiton.docs/docs/6.x/branding/).

## Cartographie

### IA & Agents


| Bolt / Kit                                            | Rôle             | Priorité | Vague                           | Spec                                                            |
| ------------------------------------------------- | ---------------- | -------- | ------------------------------- | --------------------------------------------------------------- |
| [`@raiton/ai`](raiton-ai/README.md)               | Gateway IA       | P0       | Vague 1 — Agent-native          | [spec](raiton-ai/specs/001-ai-foundation/spec.md)               |
| [`@raiton/agents`](raiton-agents/README.md)       | Runtime d'agents | P0       | Vague 1 — Agent-native          | [spec](raiton-agents/specs/001-agents-foundation/spec.md)       |
| [`@raiton/knowledge`](raiton-knowledge/README.md) | RAG & mémoire    | P1       | Vague 3 — Adoption & production | [spec](raiton-knowledge/specs/001-knowledge-foundation/spec.md) |


### Trust, Crypto & Compliance


| Bolt / Kit                                              | Rôle                        | Priorité | Vague                       | Spec                                                              |
| --------------------------------------------------- | --------------------------- | -------- | --------------------------- | ----------------------------------------------------------------- |
| [`@raiton/vault`](raiton-vault/README.md)           | Coffre-fort cryptographique | P0       | Vague 2 — Trust             | [spec](raiton-vault/specs/001-vault-foundation/spec.md)           |
| [`@raiton/trust`](raiton-trust/README.md)           | Confiance numérique         | P2       | Vague 2 — Trust (extension) | [spec](raiton-trust/specs/001-trust-foundation/spec.md)           |
| [`@raiton/compliance`](raiton-compliance/README.md) | Conformité exécutable       | P1       | Vague 2 — Trust             | [spec](raiton-compliance/specs/001-compliance-foundation/spec.md) |


### Application Services & DX


| Bolt / Kit                                                  | Rôle                    | Priorité | Vague                                  | Spec                                                                  |
| ------------------------------------------------------- | ----------------------- | -------- | -------------------------------------- | --------------------------------------------------------------------- |
| [`@raiton/notify`](raiton-notify/README.md)             | Notifications           | P1       | Vague 3 — Adoption & production        | [spec](raiton-notify/specs/001-notify-foundation/spec.md)             |
| [`@raiton/storage`](raiton-storage/README.md)           | Fichiers & médias       | P1       | Vague 3 — Adoption & production        | [spec](raiton-storage/specs/001-storage-foundation/spec.md)           |
| [`@raiton/studio`](raiton-studio/README.md)             | Back-office & DX        | P1       | Vague 3 — Adoption & production        | [spec](raiton-studio/specs/001-studio-foundation/spec.md)             |
| [`@raiton/payments`](raiton-payments/README.md)         | Paiements & abonnements | P2       | Vague 3 — Adoption & production        | [spec](raiton-payments/specs/001-payments-foundation/spec.md)         |
| [`@raiton/workflow`](raiton-workflow/README.md)         | Workflows durables      | P2       | Vague 3 — Adoption & production        | [spec](raiton-workflow/specs/001-workflow-foundation/spec.md)         |
| [`@raiton/search`](raiton-search/README.md)             | Recherche               | P2       | Vague 3 — Adoption & production        | [spec](raiton-search/specs/001-search-foundation/spec.md)             |
| [`@raiton/webhooks`](raiton-webhooks/README.md)         | Webhooks                | P2       | Vague 3 — Adoption & production        | [spec](raiton-webhooks/specs/001-webhooks-foundation/spec.md)         |
| [`@raiton/flags`](raiton-flags/README.md)               | Feature flags           | P2       | Vague 3 — Adoption & production        | [spec](raiton-flags/specs/001-flags-foundation/spec.md)               |
| [`@raiton/integrations`](raiton-integrations/README.md) | Intégrations            | P2       | Vague 3 — Adoption & production        | [spec](raiton-integrations/specs/001-integrations-foundation/spec.md) |
| [`@raiton/gateway`](raiton-gateway/README.md)           | Passerelle de microservices | P1       | Vague 3 — Adoption & production        | [spec](raiton-gateway/specs/001-gateway-foundation/spec.md)           |
| [`@raiton/i18n`](raiton-i18n/README.md)                 | Internationalisation    | P3       | Vague 4 — Écosystème & verticalisation | [spec](raiton-i18n/specs/001-i18n-foundation/spec.md)                 |
| [`@raiton/analytics`](raiton-analytics/README.md)       | Analytics               | P3       | Vague 4 — Écosystème & verticalisation | [spec](raiton-analytics/specs/001-analytics-foundation/spec.md)       |
| [`@raiton/testing`](raiton-testing/README.md)           | Kit de test             | P3       | Vague 4 — Écosystème & verticalisation | [spec](raiton-testing/specs/001-testing-foundation/spec.md)           |
| [`@raiton/realtime`](raiton-realtime/README.md)         | Temps réel              | P3       | Vague 4 — Écosystème & verticalisation | [spec](raiton-realtime/specs/001-realtime-foundation/spec.md)         |


### Domain Kits


| Bolt / Kit                                                      | Rôle            | Priorité    | Vague                                  | Spec                                                                      |
| ----------------------------------------------------------- | --------------- | ----------- | -------------------------------------- | ------------------------------------------------------------------------- |
| [`@raiton/kit-commerce`](raiton-kit-commerce/README.md)     | Kit commerce    | P3 — pilote | Vague 4 — Verticalisation (kit pilote) | [spec](raiton-kit-commerce/specs/001-kit-commerce-foundation/spec.md)     |
| [`@raiton/kit-fintech`](raiton-kit-fintech/README.md)       | Kit fintech     | P3          | Vague 4 — Verticalisation              | [spec](raiton-kit-fintech/specs/001-kit-fintech-foundation/spec.md)       |
| [`@raiton/kit-healthcare`](raiton-kit-healthcare/README.md) | Kit santé       | P3          | Vague 4 — Verticalisation              | [spec](raiton-kit-healthcare/specs/001-kit-healthcare-foundation/spec.md) |
| [`@raiton/kit-education`](raiton-kit-education/README.md)   | Kit éducation   | P3          | Vague 4 — Verticalisation              | [spec](raiton-kit-education/specs/001-kit-education-foundation/spec.md)   |
| [`@raiton/kit-logistics`](raiton-kit-logistics/README.md)   | Kit logistique  | P3          | Vague 4 — Verticalisation              | [spec](raiton-kit-logistics/specs/001-kit-logistics-foundation/spec.md)   |
| [`@raiton/kit-booking`](raiton-kit-booking/README.md)       | Kit réservation | P3          | Vague 4 — Verticalisation              | [spec](raiton-kit-booking/specs/001-kit-booking-foundation/spec.md)       |
| [`@raiton/kit-crm`](raiton-kit-crm/README.md)               | Kit CRM         | P3          | Vague 4 — Verticalisation              | [spec](raiton-kit-crm/specs/001-kit-crm-foundation/spec.md)               |
| [`@raiton/kit-helpdesk`](raiton-kit-helpdesk/README.md)     | Kit helpdesk    | P3          | Vague 4 — Verticalisation              | [spec](raiton-kit-helpdesk/specs/001-kit-helpdesk-foundation/spec.md)     |
| [`@raiton/kit-cms`](raiton-kit-cms/README.md)               | Kit CMS         | P3          | Vague 4 — Verticalisation              | [spec](raiton-kit-cms/specs/001-kit-cms-foundation/spec.md)               |


## Vagues de livraison


| Vague                            | Objectif                                    | Bolts / Kits                                                                                                                                                                                           |
| -------------------------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 — Agent-native                 | Prouver le positionnement différenciant     | `@raiton/ai`, `@raiton/agents`                                                                                                                                                                    |
| 2 — Trust                        | Débloquer les marchés régulés               | `@raiton/vault`, `@raiton/compliance`, puis `@raiton/trust`                                                                                                                                       |
| 3 — Adoption & production        | Couvrir les besoins universels et la DX     | `@raiton/knowledge`, `@raiton/notify`, `@raiton/storage`, `@raiton/studio`, `@raiton/payments`, `@raiton/workflow`, `@raiton/search`, `@raiton/webhooks`, `@raiton/flags`, `@raiton/integrations`, `@raiton/gateway` |
| 4 — Écosystème & verticalisation | Finir la plateforme et livrer un kit pilote | `@raiton/i18n`, `@raiton/analytics`, `@raiton/testing`, `@raiton/realtime`, `@raiton/kit-*`                                                                                                       |


> **Ordre de création détaillé** : dépendances, chemins critiques, pistes parallèles et portes de sortie dans [`ROADMAP.md`](./ROADMAP.md). Résumé : `ai → agents → vault → compliance → i18n → storage → notify → knowledge → studio → workflow → trust → payments → search → webhooks → flags → integrations → gateway → analytics → realtime → testing → kit-commerce → kit-fintech → kit-healthcare → kit-logistics → kit-booking → kit-education → kit-crm → kit-helpdesk → kit-cms`.

## Conventions

- Chaque Bolt et Kit suit le standard **« Raiton Bolt 2026 »** : capacités activables, contrat d'adaptateur, contrats schema-first, REST/GraphQL/MCP, CQRS/events/queues/outbox, CLI, ressources Studio, hooks vault/compliance/IA, docs EN/FR et tests.
- Chaque spec est rédigée avec le gabarit SpecKit de `raiton-auth` : histoires priorisées et testables indépendamment, exigences fonctionnelles, entités, critères de succès, hypothèses et checklist de qualité.
- Les Bolts ne réimplémentent jamais MCP, events, queues, contrats, auth ou crypto primitives : ils les consomment.
- Chaque Bolt expose son plugin, ses contrôleurs, jobs, handlers CQRS/GraphQL, outils MCP et tout autre artefact montable via l'**Artifact Bridge** (`"raiton": { "artifacts": "./source/artifacts.ts" }`). Le consommateur ne monte jamais un Bolt à la main. Les artefacts montables (contrôleurs, handlers CQRS, resolvers GraphQL, serveurs MCP, schedulers et processeurs de queue) sont `@Hookable()` afin que les applications puissent les observer avec les hooks d'artefacts `@HookFor(...)`. Détail dans [`AGENTS.md`](./AGENTS.md#artifact-bridge).
- Les kits métier assemblent les Bolts génériques ; ils ne les forkent pas.
- Aucun Bolt ni Kit ne démarre sans spec validée, plan, contrats publics et tâches dérivés.
- **Langues de la documentation** : la documentation publique est bilingue anglais + français, **anglais par défaut**. `README.md` et `docs/*.md` sont en anglais ; `README.fr.md` et `docs/*.fr.md` sont les traductions françaises. Détail dans [`AGENTS.md`](./AGENTS.md#langues-de-la-documentation).
- **Isolation des dépendances** : ce dépôt n'est pas un workspace. Chaque Bolt ou Kit déclare ses dépendances `@raiton/*` par version SemVer publiée sur npmjs. `workspace:*`, `file:`, `link:`, `portal:`, les chemins relatifs, les liens Git et `npm link`/`bun link` sont interdits. Détail et checklist dans [`AGENTS.md`](./AGENTS.md).