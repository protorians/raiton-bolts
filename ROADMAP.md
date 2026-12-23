# Raiton Bolts — ordre de création

**Statut** : v1 — 2026-12-03  
**Objet** : ordre d'implémentation des 29 Bolts et Kits, de la spec au package livré.  
**Hypothèse** : les specs SpecKit existent déjà ; « créer » signifie passer de `spec.md` à `plan.md`, `tasks.md`, contrats, code, tests, docs et surfaces MCP/CLI.

> **Principe** : l'ordre n'est pas seulement la priorité commerciale. Il respecte les dépendances techniques, le chemin critique du premier kit et la règle « aucune brique générique n'est forkée par une verticale ».

---

## 1. Arbitrages d'ordonnancement

Cinq ajustements par rapport à l'ordre brut des vagues du rapport :

1. **`@raiton/i18n` remonte avant `@raiton/notify`** — sinon les templates, erreurs et notifications naissent avec une dette de localisation.
2. **`@raiton/storage` remonte avant `@raiton/knowledge`** — les connecteurs documentaires, médias et preuves de `knowledge` ont besoin d'un contrat de stockage stable.
3. **`@raiton/workflow` précède `@raiton/payments` et `@raiton/trust`** — dunning, approbations, revues KYC et tâches humaines sont des workflows durables.
4. **`@raiton/testing` est transverse dès le premier Bolt** — les factories, fakes et snapshots sont développés avec chaque Bolt ; le paquet formel n'est consolidé qu'en phase 5.
5. **`@raiton/trust` passe après `workflow`** — KYC, AML et e-signature dépendent de `vault`, `compliance`, `storage`, `notify` et de workflows d'approbation.

Ces ajustements ne changent pas les priorités P0/P1/P2/P3 ; ils changent l'ordre de livraison pour éviter les implémentations jetables.

---

## 2. Ordre officiel des 29 Bolts et Kits

### Phase 1 — Agent-native

| # | Bolt / Kit | Prio | Dépend de | Pourquoi maintenant |
|---|---|---|---|---|
| 1 | [`@raiton/ai`](raiton-ai/specs/001-ai-foundation/spec.md) | P0 | Raiton core, auth | Socle modèle : providers, routage, prompts, coûts, guardrails, évals. Débloque `agents`, `knowledge` et tous les usages IA. |
| 2 | [`@raiton/agents`](raiton-agents/specs/001-agents-foundation/spec.md) | P0 | `ai`, MCP, auth | Flagship : runtime, outils, mémoire, planification, approbations, traces rejouables. Transforme MCP + artifacts en plateforme agent-native. |

**Porte de sortie** : un agent outillé s'exécute avec un modèle fake, trace ses étapes, respecte un budget et se rejoue ; `ai` peut changer de fournisseur sans modifier l'application.

### Phase 2 — Trust

| # | Bolt / Kit | Prio | Dépend de | Pourquoi maintenant |
|---|---|---|---|---|
| 3 | [`@raiton/vault`](raiton-vault/specs/001-vault-foundation/spec.md) | P0 | auth, crypto Raiton | Cycle de vie des clés, KMS, chiffrement de champ, signature, crypto-shredding. Débloque `compliance`, `storage`, `trust` et les kits régulés. |
| 4 | [`@raiton/compliance`](raiton-compliance/specs/001-compliance-foundation/spec.md) | P1 | auth, `vault` | Classification, rétention, DSR, politiques et preuves. Prérequis de `trust` et de toutes les verticales régulées. |

**Porte de sortie** : un champ chiffré est recherchable par index aveugle ; une clé tourne sans downtime ; une DSR de test produit une preuve signée.

### Phase 3 — Adoption

| #   | Bolt / Kit                                                                         | Prio | Dépend de                                                                        | Pourquoi maintenant                                                                                                                                |     |
| --- | ------------------------------------------------------------------------------ | ---- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | --- |
| 5   | [`@raiton/i18n`](raiton-i18n/specs/001-i18n-foundation/spec.md)                | P3   | auth                                                                             | Catalogues typés, ICU, négociation, surcharges tenant. Remonté pour que `notify` et les erreurs soient localisés dès le départ.                    |     |
| 6   | [`@raiton/storage`](raiton-storage/specs/001-storage-foundation/spec.md)       | P1   | `vault`, `compliance`                                                            | Fichiers, médias, presigned, quotas, antivirus. Fondation de `knowledge`, `trust`, `notify` et des kits.                                           |     |
| 7   | [`@raiton/notify`](raiton-notify/specs/001-notify-foundation/spec.md)          | P1   | `i18n`, `storage`, auth                                                          | Email, SMS, push, in-app, préférences, digests. Débloque `workflow`, `payments` et les parcours clients.                                           |     |
| 8   | [`@raiton/knowledge`](raiton-knowledge/specs/001-knowledge-foundation/spec.md) | P1   | `ai`, `storage`, auth                                                            | RAG, ingestion, retrieval hybride, citations, permissions. Débloque `search`, la mémoire avancée d'agents et les assistants métier.                |     |
| 9   | [`@raiton/studio`](raiton-studio/specs/001-studio-foundation/spec.md)          | P1   | contrats `ai`, `agents`, `vault`, `compliance`, `notify`, `storage`, `knowledge` | Back-office, data explorer, inspecteurs, playground, console d'agents. Un shell peut démarrer après `agents`, mais la version complète arrive ici. |     |

**Porte de sortie** : un back-office CRUD est généré depuis les contrats ; un job échoué est inspecté et rejoué ; une notification localisée respecte les préférences ; un RAG répond avec citations.

### Phase 4 — Production

| # | Bolt / Kit | Prio | Dépend de | Pourquoi maintenant |
|---|---|---|---|---|
| 10 | [`@raiton/workflow`](raiton-workflow/specs/001-workflow-foundation/spec.md) | P2 | `notify`, `studio`, queues | Sagas, compensation, timers, tâches humaines. Précède `payments`, `trust` et les kits. |
| 11 | [`@raiton/trust`](raiton-trust/specs/001-trust-foundation/spec.md) | P2 | `vault`, `compliance`, `storage`, `notify`, `workflow` | KYC/KYB, AML, verifiable credentials, e-signature, horodatage. Ouvre fintech, santé, legal et secteur public. |
| 12 | [`@raiton/payments`](raiton-payments/specs/001-payments-foundation/spec.md) | P2 | `workflow`, `notify`, `compliance`, `vault`, `studio` | Checkout, abonnements, entitlements, factures, taxes, dunning. Débloque commerce, booking et education. |
| 13 | [`@raiton/search`](raiton-search/specs/001-search-foundation/spec.md) | P2 | `knowledge`, `ai`, auth | Full-text, hybride, facettes, réindexation. Débloque commerce, CRM, CMS et logistique. |
| 14 | [`@raiton/webhooks`](raiton-webhooks/specs/001-webhooks-foundation/spec.md) | P2 | `vault`, `compliance`, events | Endpoints signés, retries, DLQ, replay. Débloque `integrations` et les partenaires. |
| 15 | [`@raiton/flags`](raiton-flags/specs/001-flags-foundation/spec.md) | P2 | auth, `compliance`, `studio` | Ciblage, rollout, kill switch, A/B. Débloque le déploiement progressif des features IA et l'analytique. |
| 16 | [`@raiton/integrations`](raiton-integrations/specs/001-integrations-foundation/spec.md) | P2 | `webhooks`, `vault`, auth | Connecteurs, OAuth tokens, rate-limit, syncs. Débloque CRM, booking et les kits. |
| 16b | [`@raiton/gateway`](raiton-gateway/specs/001-gateway-foundation/spec.md) | P1 | auth, vault, events | Passerelle edge et service→service : routage, identité de service, politiques, résilience, audit. |

**Porte de sortie** : un workflow compense un échec ; une vérification KYC de test est traçable ; un abonnement débloque un entitlement ; une recherche hybride filtre par tenant ; un webhook signé est rejoué sans doublon.

### Phase 5 — Écosystème

| # | Bolt / Kit | Prio | Dépend de | Pourquoi maintenant |
|---|---|---|---|---|
| 17 | [`@raiton/analytics`](raiton-analytics/specs/001-analytics-foundation/spec.md) | P3 | `flags`, `compliance`, auth | Funnels, rétention, cohortes, CDP. Consomme les événements et expositions produits par les Bolts et Kits précédents. |
| 18 | [`@raiton/realtime`](raiton-realtime/specs/001-realtime-foundation/spec.md) | P3 | `notify`, `agents`, auth | Présence, broadcast, collaboration, repli SSE. Débloque logistique, helpdesk et collaboration. |
| 19 | [`@raiton/testing`](raiton-testing/specs/001-testing-foundation/spec.md) | P3 | tous les contrats | Formalisation du kit de test. Les helpers sont développés dès le premier Bolt ; le paquet consolidé arrive ici. |

**Porte de sortie** : un funnel et une cohorte sont calculés ; une session temps réel isolée par tenant fonctionne ; les snapshots de contrats couvrent les 18 packages précédents.

### Phase 6 — Verticales

| # | Kit | Prio | Dépend de | Pourquoi cet ordre |
|---|---|---|---|---|
| 20 | [`@raiton/kit-commerce`](raiton-kit-commerce/specs/001-kit-commerce-foundation/spec.md) | P3 — pilote | `payments`, `storage`, `search`, `notify`, `workflow`, `compliance` | Kit pilote : prouve l'assemblage de bout en bout sur un parcours connu. |
| 21 | [`@raiton/kit-fintech`](raiton-kit-fintech/specs/001-kit-fintech-foundation/spec.md) | P3 | `vault`, `trust`, `payments`, `workflow`, `compliance` | Verticale régulée à forte valeur ; valide le duo vault + trust. |
| 22 | [`@raiton/kit-healthcare`](raiton-kit-healthcare/specs/001-kit-healthcare-foundation/spec.md) | P3 | auth, `storage`, `notify`, `workflow`, `compliance`, `vault` | HIPAA/GDPR/FHIR ; valide la conformité et les données sensibles. |
| 23 | [`@raiton/kit-logistics`](raiton-kit-logistics/specs/001-kit-logistics-foundation/spec.md) | P3 | `realtime`, `search`, `notify`, `workflow`, `storage` | Tracking et tournées ; valide le temps réel et les événements. |
| 24 | [`@raiton/kit-booking`](raiton-kit-booking/specs/001-kit-booking-foundation/spec.md) | P3 | `notify`, `payments`, `workflow`, `integrations` | Réservation et acomptes ; valide paiements, calendriers et no-show. |
| 25 | [`@raiton/kit-education`](raiton-kit-education/specs/001-kit-education-foundation/spec.md) | P3 | `storage`, `notify`, `payments`, `workflow`, `vault` | Cours et certificats ; valide stockage, paiement et signature. |
| 26 | [`@raiton/kit-crm`](raiton-kit-crm/specs/001-kit-crm-foundation/spec.md) | P3 | `search`, `notify`, `analytics`, `integrations` | Contacts et pipeline ; valide recherche, segmentation et sync email. |
| 27 | [`@raiton/kit-helpdesk`](raiton-kit-helpdesk/specs/001-kit-helpdesk-foundation/spec.md) | P3 | `notify`, `search`, `workflow`, `analytics`, `agents` | Support et SLA ; valide agents, connaissance et CSAT. |
| 28 | [`@raiton/kit-cms`](raiton-kit-cms/specs/001-kit-cms-foundation/spec.md) | P3 | `storage`, `i18n`, `search`, `webhooks`, `studio` | Contenu et delivery ; valide i18n, médias, preview et API. |

**Porte de sortie** : le kit pilote passe un parcours complet avec un Bolt générique par dépendance, sans fork ; les preuves de conformité sont produites.

---

## 3. Chemins critiques

### Chemin critique « différenciation »

```text
ai → agents → studio (console d'agents) → knowledge (mémoire/RAG) → helpdesk/CRM
```

C'est le chemin qui prouve le positionnement agent-native. Il ne doit pas être ralenti par les kits.

### Chemin critique « premier kit rentable »

```text
vault → compliance → storage → notify → workflow → payments → search → kit-commerce
```

C'est le chemin qui mène au premier kit pilote. `agents` et `trust` ne sont pas nécessaires pour commerce, mais `vault` et `compliance` le sont pour les données clients et les preuves.

### Chemin critique « marchés régulés »

```text
vault → compliance → storage → notify → workflow → trust → kit-fintech / kit-healthcare
```

C'est le chemin des verticales à forte valeur. Il ne peut pas être accéléré en sautant `workflow` ou `storage`.

---

## 4. Pistes parallèles

Une fois les contrats P0 stabilisés, quatre pistes peuvent avancer en parallèle :

| Piste | Séquence | Condition de démarrage |
|---|---|---|
| **Agent-native** | `ai` → `agents` → `knowledge` → `realtime` → `kit-helpdesk` | Contrats `ai` et MCP stables |
| **Trust** | `vault` → `compliance` → `trust` → `kit-fintech` / `kit-healthcare` | Contrat auth/tenant stable |
| **Product & DX** | `i18n` → `storage` → `notify` → `studio` → `workflow` → `payments` → `search` → `webhooks` → `flags` → `integrations` | Contrats `vault`, `compliance`, `auth` stables |
| **Écosystème** | `analytics` → `realtime` → `testing` → kits restants | Events et flags producteurs disponibles |

> Une piste ne peut pas consommer un Bolt d'une autre piste avant que son contrat public et son adaptateur en mémoire ne soient gelés.

---

## 5. Portes de sortie par Bolt ou Kit

Chaque Bolt ou Kit ne passe à l'étape suivante que si :

1. **Spec** : `spec.md` validé, checklist complète, `plan.md` et `tasks.md` dérivés.
2. **Contrat** : contrats schema-first, erreurs, événements et scopes publiés.
3. **Adaptateur** : contrat ORM-agnostique, adaptateur in-memory, tests de contrat verts.
4. **Surfaces** : REST + MCP + CLI minimale ; GraphQL et Studio selon la capacité.
5. **Sécurité** : test de fuite inter-tenant, secrets absents des logs, refus fail-closed.
6. **Observabilité** : métriques, traces, audit et coûts si pertinent.
7. **Docs** : README FR/EN, `llms.txt`, `AGENTS.md`, guide de migration.
8. **Intégration** : au moins un Bolt consommateur ou un kit pilote l'utilise sans fork.

---

## 6. Ce qu'il ne faut pas faire

- **Ne pas commencer un kit avant ses briques génériques** : chaque kit qui précède `notify`, `storage` ou `payments` réimplémente ces briques.
- **Ne pas construire `trust` avant `vault`, `compliance`, `storage`, `notify` et `workflow`** : sinon KYC, preuves et signatures seront des coquilles.
- **Ne pas construire `analytics` avant `flags` et les producteurs d'événements** : les funnels seraient vides ou simulés.
- **Ne pas construire `studio` complet avant que les contrats P1 soient stables** : il générerait des écrans sur des contrats mouvants.
- **Ne pas traiter `testing` comme une phase finale** : les factories et fakes de chaque Bolt ou Kit sont livrés avec le package.
- **Ne pas démarrer les verticales P3 avant la stabilisation des briques P0/P1** qu'elles réutilisent.

---

## 7. Résumé exécutif

**Ordre recommandé, en une ligne :**

```text
ai → agents → vault → compliance → i18n → storage → notify → knowledge → studio
→ workflow → trust → payments → search → webhooks → flags → integrations
→ gateway → analytics → realtime → testing → kit-commerce → kit-fintech → kit-healthcare
→ kit-logistics → kit-booking → kit-education → kit-crm → kit-helpdesk → kit-cms
```

**Si une seule équipe** : suivre cette ligne dans l'ordre.  
**Si deux équipes** : lane Agent (`ai`, `agents`, `knowledge`, `realtime`) et lane Trust/Product (`vault`, `compliance`, `i18n`, `storage`, `notify`, `workflow`, `trust`, `payments`).  
**Si trois équipes** : ajouter une lane DX (`studio`, `search`, `webhooks`, `flags`, `integrations`, `gateway`, `analytics`, `testing`) qui sécurise les contrats et les surfaces.
