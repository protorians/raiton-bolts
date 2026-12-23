# Conception — `@raiton/gateway`, Bolt de passerelles

**Date** : 2026-12-23
**Statut** : proposition à valider
**Paquet** : `@raiton/gateway` (nouveau dépôt Git autonome, dossier `raiton-gateway/`)
**Framework cible** : Raiton `6.23.2-beta.51`
**Approche retenue** : un Bolt unique, moteur partagé, deux modes activables (`edge` et `service`)

## 1. Intention et pourquoi

Raiton fournit les primitives d'application (contrôleurs, contrats schema-first, auth,
vault, events/queues, observabilité) mais aucun Bolt ne porte la communication entre
microservices ni la porte d'entrée unique d'un ensemble de services. `@raiton/webhooks`
exclut explicitement l'API gateway de son périmètre ; `@raiton/integrations` traite les
services tiers sortants ; `@raiton/auth` authentifie des utilisateurs, pas des charges de
travail.

`@raiton/gateway` comble ce manque avec un moteur unique de routage, d'identité et de
politiques, utilisé dans deux modes :

- **`edge`** : un point d'entrée pour les clients externes qui authentifie, applique les
  politiques et route vers les microservices internes.
- **`service`** : les échanges service → service passent par la passerelle, qui porte
  l'identité de service, l'autorisation, l'intégrité et la résilience.

Le même modèle de route et de politique sert les deux modes, pour éviter deux vérités
de sécurité divergentes.

## 2. Objectifs, non-objectifs, anti-objectifs

### Objectifs

- Offrir une porte d'entrée unique et un point de passage service → service avec un seul
  modèle de routage, d'identité et de politiques.
- Rendre chaque décision d'accès explicite, vérifiable et auditable (allow/deny motivés,
  identifiant de corrélation, aucun en-tête d'identité entrant accepté sans vérification).
- Être fail-closed par défaut : route sans politique, service inconnu, clé absente ou
  adaptateur incomplet refusent au démarrage ou à la requête.
- S'installer et se diagnostiquer en moins de quinze minutes avec un adaptateur mémoire
  et des transports factices, sans réseau ni secret réel (preset de test).
- Consommer les primitives Raiton et les Bolts voisins (`@raiton/auth`, `@raiton/vault`,
  `@raiton/studio`, `@raiton/agents`, `@raiton/compliance`) sans les réimplémenter.

### Non-objectifs

- Remplacer Envoy/Istio ou un maillage de services complet : pas d'injection de sidecar,
  pas de gestion de certificats, pas de load-balancer L4.
- Être un fournisseur d'identité : les utilisateurs et sessions viennent de `@raiton/auth`.
- Être un bus d'événements, un moteur de webhooks ou un connecteur d'intégration tiers.
- Supporter gRPC ou un protocole binaire en v1 : HTTP/HTTPS avec streaming SSE et
  WebSocket d'abord.
- Fournir un moteur de transformation de corps arbitraire (templates complexes, scripts) :
  les transformations se limitent à des règles déclaratives (en-têtes, chemins, tailles).

### Anti-objectifs (échec même si ça « marche »)

- Un mode permissif implicite : une route sans politique explicite qui passe quand même.
- Faire confiance aux en-têtes d'identité fournis par le client ou par un service amont.
- Journaliser des secrets, jetons ou données personnelles brutes.
- Dupliquer la logique entre les surfaces REST, GraphQL, MCP, CLI et les modes edge/service.
- Coupler le cœur à un ORM ou à un fournisseur cloud concret.

## 3. Contraintes

- **Standard Raiton Bolt 2026** : capacités activables indépendamment, contrat d'adaptateur
  + adaptateur mémoire + générateur ORM, contrats schema-first, CQRS/events/queues/outbox/
  idempotence, CLI, ressources Studio, hooks vault/compliance/IA, docs EN/FR, tests.
- **Artifact Bridge** : `"raiton": { "artifacts": "./source/artifacts.ts" }` ; le
  consommateur ne monte rien à la main ; les artefacts montables (contrôleurs, handlers
  CQRS, résolveurs, serveur MCP, schedulers, processeurs de queue) sont `@Hookable()`.
- **Isolation** : dépôt Git autonome, dépendances `@raiton/*` uniquement par versions npm
  publiées, aucun `workspace:*`, `file:`, `link:` ou alias `paths`.
- **ORM-agnostique** : aucune importation d'ORM ni de client SQL dans `source/`.
- **Fail-closed** et **multi-tenant optionnel mais étanche** (le tenant est résolu côté
  serveur, une ressource étrangère et une ressource inexistante produisent le même refus).
- **Cycle Git** : initialisation sur `main` (socle minimal, skills SpecKit, workflow de
  publication adapté à `@raiton/gateway`), puis développement sur `beta`, `main` seulement
  après validation. `specs/` et `.specify/` ne sont jamais versionnés.
- **Documentation bilingue** : anglais dans `README.md` et `docs/*.md`, français dans
  `README.fr.md` et `docs/*.fr.md`, sélecteur de langue, aucun `README.en.md`.
- **Hooks optionnels** : aucun import statique des peers optionnels (`auth`, `vault`,
  `compliance`, `studio`, `agents`, `ai`), uniquement via `GatewayHooks`.
- **Raiton 6.23.2-beta.51** : ne pas réimplémenter routeur, bus d'événements, bus
  CQRS, files, GraphQL, cache, validateur, harvester ni décision d'authentification.

## 4. Approches considérées

1. **Bolt unique `@raiton/gateway`, moteur partagé, deux modes** — retenue. Un seul modèle
   de route, de politique et d'identité ; les modes sont des capacités activables ; coût
   contenu en un dépôt et une spec.
2. **Deux Bolts (`@raiton/api-gateway` + `@raiton/service-mesh`)** — périmètres nets mais
   routage, politiques et identité communs à dupliquer ou à extraire dans un troisième
   package ; triple le coût de spécification et de publication.
3. **Passerelle embarquée/sidecar dans chaque service** — latence minimale mais devient un
   sujet d'exploitation (distribution de configuration, versions, arrêt des services) et
   ne supprime pas le besoin d'une porte d'entrée centrale edge.

## 5. Architecture

### 5.1 Plan de contrôle et plan de données

- **Plan de contrôle** : API REST (`GatewayController`), CLI, MCP, Studio et CQRS pour
  gérer services, routes, politiques, consommateurs, identités et révisions de
  configuration. Chaque modification produit un brouillon, puis une **révision publiée
  immuable** après validation (routes résolvables, services cibles connus, politiques
  complètes). Rollback = republication d'une révision antérieure.
- **Plan de données** : processus proxy autonome qui charge un instantané de révision
  publiée, route les requêtes entrantes et sortantes, vérifie identités et politiques,
  applique la résilience et émet les traces/audits. Un changement de révision est un
  échange atomique d'instantané ; une révision invalide n'est jamais chargée.
- Le proxy data plane s'appuie sur les contrôleurs et le serveur HTTP Raiton ; il expose
  des routes catch-all pour `edge` et `service`, protégées par les mêmes gardes.
- Les appelants service → service peuvent aussi vérifier localement le jeton signé via un
  **vérificateur public** (`createGatewayVerifier`) : la passerelle n'est pas le seul
  point de contrôle, un service qui reçoit un appel direct reste protégé.

**Déploiement (appel v1)** : un seul paquet, deux formes de déploiement. Par défaut, une
application Raiton monte le plugin avec le plan de contrôle et les modes actifs (tout-en-un).
La configuration `gateway.role` (`all` | `control` | `data`) permet de séparer : une
application de contrôle (surfaces d'administration seulement) et un processus data plane
(`createGatewayDataPlane()` / commande `raiton-gateway serve`) qui ne monte que les
listeners `edge`/`service` et les routes de santé. Le plan de données apprend les nouvelles
révisions par abonnement au dépôt de l'adaptateur + sondage périodique configurable, par
l'événement Raiton `gateway.config.published` en tout-en-un, et par un rechargement explicite
(`raiton gateway reload` ou signal) ; chaque chargement remplace l'instantané atomiquement et
échoue sans impact si la révision est invalide.

**Sécurité du plan de contrôle (appel v1)** : toute surface d'administration (REST,
GraphQL, MCP, Studio, CLI distante) refuse par défaut. Elle exige un autorisateur explicite
configuré via `GatewayHooks.authorizeControlPlane` (délégué à `@raiton/auth` ou à un
équivalent) et un scope d'administration déclaré (défaut `gateway:admin`, configurable).
Sans autorisateur configuré, le montage du plan de contrôle échoue au démarrage (fail-closed).
Le preset de test fournit un autorisateur factice déterministe. Toute mutation du plan de
contrôle est auditée.

### 5.2 Modèle de domaine

- `Service` : identifiant logique, propriétaire, tenant, environnement, statut, endpoints
  amont (URL de base, poids, santé), capacités déclarées, version de contrat.
- `Route` : mode (`edge` ou `service`), tenant, environnement, correspondance (hôte,
  préfixe/chemin, méthode, en-têtes), service cible, réécriture de chemin autorisée,
  limites (taille de corps, timeout), politique(s) attachée(s), plage de versions de
  contrat attendue de l'amont.
- `Policy` : tenant, environnement, appelant autorisé (consommateur ou service), cibles
  autorisées, scopes requis, méthodes, quotas/débits, règles d'en-têtes (lecture,
  suppression, injection), CORS pour edge, capacités requises de la cible.
- `Consumer` : client externe déclaré (nom, type de credential géré par `@raiton/auth`,
  quotas, propriétaire, tenant).
- `ServiceIdentity` : identité de charge de travail (identifiant de service, tenant,
  clé ou credential chiffré via `@raiton/vault`, statut, rotation, révocation).
- `ConfigRevision` : numéro, portée `(tenant, environnement)`, contenu validé, auteur,
  horodatage, statut (brouillon/publiée/archivée), empreinte ; immuable une fois publiée.
- `DecisionLog` / `AuditRecord` : identifiant de corrélation, acteur, cible, route, mode,
  politique appliquée, résultat (allow/deny), motif, latence, code d'erreur catalogué.
- `CircuitState` / compteurs de résilience : état par service/route, fenêtres, éjection.

Toutes les entités sont persistées via `GatewayAdapter` (mémoire + générateur ORM) et
portent un tenant lorsque le multi-tenant est actif.

**Portée tenant/environnement (appel v1)** : en mono-tenant, la portée par défaut est
`(default, default)`. En multi-tenant, le tenant d'une requête edge est résolu côté serveur
depuis le principal authentifié ou un mapping d'hôte configuré, jamais depuis un en-tête
client ; en mode service, il vient de l'identité de service vérifiée. L'environnement est
une propriété de configuration d'instance et de la révision. Une révision est identifiée par
`(tenant, environnement)` ; un data plane peut servir plusieurs tenants en résolvant le tenant
avant la sélection de route et de révision, avec des instantanés séparés par tenant. Une
route, un service ou une politique d'un autre tenant est introuvable.

**Capacités déclarées et version de contrat (appel v1)** : `capacitesDeclarees` sert aux
vérifications de publication et de diagnostic (une politique qui exige une capacité absente
chez la cible bloque la publication). `versionDeContrat` est confrontée à la plage déclarée
par la route ; une incompatibilité bloque la publication de la révision. Ces champs ne
déclenchent aucune transformation à l'exécution.

### 5.3 Modèle de sécurité (menaces principales)

- **Identité entrante** : aucun en-tête d'identité (`X-User-Id`, `X-Service-Id`,
  `X-Scopes`, …) n'est cru. Les en-têtes hop-by-hop et d'identité sont supprimés en
  entrée ; la passerelle n'injecte le contexte d'identité signé qu'après vérification.
- **Edge** : authentification déléguée à `@raiton/auth` (session, clé API, OAuth/OIDC),
  mapping du principal externe vers un contexte interne signé (sujet, tenant, scopes,
  audience du service cible). Cookies de session : relais contrôlé, jamais copie brute
  des secrets vers l'amont.
- **Service → service** : identité de service prouvée par credential (secret statique
  haché, paire de clés vaultée ou fédération de type client credentials). La passerelle
  émet un **jeton de service court** signé (audience = service cible, scopes, expiration
  courte, identifiant unique anti-rejeu) ; les appelants ne fabriquent jamais eux-mêmes
  ce jeton. Le vérificateur public contrôle signature, audience, expiration, émetteur et
  scopes. Deux chemins sont supportés (appel v1) : le **proxy** (l'appel transite par la
  passerelle, chemin par défaut) et l'**échange de jeton** (l'appelant s'authentifie
  auprès de la passerelle, obtient un jeton court pour l'audience cible, puis appelle
  directement le service, qui vérifie le jeton avec `createGatewayVerifier`). Les deux
  chemins partagent le même moteur d'identité et de politiques ; l'échange de jeton est
  désactivable indépendamment.
- **mTLS** : contrat de listener optionnel (terminaison TLS, extraction du certificat
  client → identité de service). Quand TLS est terminé à la passerelle, une signature de
  message (via `@raiton/vault`) protège l'intégrité de bout en bout vers le service.
- **Autorisation** : refus par défaut ; une route sans politique applicable est refusée et
  signalée. Évaluation déterministe : identité vérifiée → route résolue → politiques
  matchées → scopes → contraintes (tenant, méthode, quota). Plusieurs politiques peuvent
  s'appliquer : **deny-overrides**, toutes les contraintes doivent être satisfaites
  (intersection), et au moins une politique doit accorder explicitement l'accès. La
  publication d'une révision refuse une route sans politique ou qui référence une
  politique inconnue.
- **Rejeu** : identifiant unique de jeton mémorisé pendant la fenêtre de validité
  (contrat d'adaptateur/cache) ; réutilisation refusée.
- **SSRF et cibles** : les URLs amont viennent uniquement du registre, pas de la requête ;
  validation de schéma et résolution contrôlée. Les plages privées (RFC1918) et les noms
  DNS internes sont autorisés pour des amonts explicitement enregistrés ; sont bloqués par
  défaut la boucle locale, link-local, les points de métadonnées cloud, multicast et les
  schémas non autorisés. La validation a lieu à la publication de la configuration et à la
  connexion (résolution DNS), sans redirection arbitraire ; l'autorisation de la boucle
  locale est un opt-in explicite réservé au preset de test.
- **Hygiène HTTP** : limites de taille, timeouts, rejet des requêtes ambiguës
  (Content-Length/Transfer-Encoding conflictuels), suppression des en-têtes hop-by-hop.
- **Streaming (appel v1)** : SSE et WebSocket sont dans le périmètre de `0.1.0-beta.0`.
  Identité et politique sont évaluées à l'ouverture de la connexion ; l'expiration du
  jeton ou la durée maximale de connexion ferme le flux (re-vérification périodique
  configurable), les limites de taille/timeout s'appliquent au handshake et non à la durée
  du flux, et les retries ne s'appliquent jamais à un flux déjà établi.
- **Secrets** : jamais journalisés ; stockage chiffré/haché via `@raiton/vault` ; rotation
  avec chevauchement et révocation immédiate ; valeurs par défaut permissives interdites.
- **Audit et vie privée** : chaque décision émet un `AuditRecord` (acteur, cible, route,
  résultat, motif) et des événements Raiton ; rédaction des secrets et données
  personnelles ; rétention déléguée aux hooks `@raiton/compliance`. L'audit de sécurité
  minimal (journal des décisions allow/deny) fait partie du socle (`foundation`/`policies`)
  et ne disparaît pas si la capacité `observability` est désactivée ; celle-ci ajoute
  métriques, spans OTel, recherche et diagnostic. L'écriture d'audit est synchrone sur le
  chemin de la requête : si le stockage d'audit est indisponible, la requête est refusée
  par défaut (fail-closed), sans option permissive implicite.
- **Tenant** : résolu côté serveur ; en multi-tenant, un service, une route, une politique
  ou un consommateur d'un autre tenant est introuvable.
- **Authentification edge (appel v1)** : aucun import statique de `@raiton/auth` ; la
  vérification passe par `GatewayHooks.authenticate` (et `GatewayHooks.authorize`), que
  l'application câble à `@raiton/auth` ou à un équivalent. Le preset de test fournit un
  authentificateur factice déterministe ; l'application fournit l'adaptateur réel.

## 6. Capacités

Chaque capacité est activable/désactivable ; une capacité désactivée ne monte ni route, ni
table, ni commande, ni outil MCP, ni dépendance d'exécution et échoue avec un code
`GATEWAY_CAPABILITY_DISABLED`. Les dépendances manquantes échouent au démarrage.

| Capacité | Code | Ce qu'elle apporte | Dépend de | Surfaces |
|---|---|---|---|---|
| `foundation` | 001 | Noyau, configuration validée, adaptateur, plugin, diagnostic, preset de test, CLI d'init, audit de sécurité minimal. | — | REST, CLI |
| `registry` | 002 | Services, endpoints amont, santé, métadonnées, découverte par adaptateur (statique + mémoire). | foundation | REST, MCP, CLI |
| `routing` | 003 | Routes edge/service, correspondance, réécriture, poids/canary, hygiène d'en-têtes, révisions publiées. | registry | REST, MCP, CLI |
| `identity` | 004 | Identités de service, credentials, émission/vérification de jetons courts, échange de jeton, contrat mTLS, vérificateur public. | foundation | REST, MCP, CLI |
| `policies` | 005 | Politiques d'autorisation (deny-overrides), scopes, quotas/débits, contraintes de tenant, règles d'en-têtes, CORS. | routing, identity | REST, MCP, CLI |
| `edge` | 006 | Point d'entrée externe : consommateurs, authentification déléguée, traduction d'identité, proxy entrant, streaming SSE/WebSocket. | policies | REST, MCP, CLI |
| `service` | 007 | Point de passage service → service : appels authentifiés, délégation, signature de bout en bout, proxy, streaming. | policies | REST, MCP, CLI |
| `resilience` | 008 | Timeouts, retries bornés aux opérations idempotentes, disjoncteur, limites de concurrence, éjection. | routing | REST, CLI |
| `observability` | 009 | Métriques, spans OTel, corrélation, recherche et diagnostic de route, redaction. | foundation | REST, MCP, CLI |

Surfaces transverses : GraphQL optionnel délégué aux mêmes handlers, serveur MCP
(`gateway.services.*`, `gateway.routes.*`, `gateway.policies.*`, `gateway.token.*`,
`gateway.simulate`, `gateway.audit.*`), ressources Studio, outils d'agents, CLI
`raiton gateway …` et binaire autonome `raiton-gateway`.

GraphQL, Studio, MCP et agents suivent le standard des autres Bolts (surfaces optionnelles,
mêmes handlers CQRS, mêmes gardes). Le détail des noms de commandes et d'outils est laissé
au plan d'implémentation.

## 7. Flux principaux

1. **Requête edge** : client → listener edge → authentification (`@raiton/auth`) →
   résolution de route → politique → quota → contexte interne signé → appel amont avec
   timeouts/retries idempotents/disjoncteur → réponse filtrée → audit + trace.
2. **Appel service → service** : deux chemins. **Proxy** : service appelant → listener
   service (credential/mTLS) → jeton court émis ou vérifié → route service → politique
   (appelant → cible, scopes) → contexte signé propagé → appel amont → audit + trace.
   **Échange de jeton** : service appelant → endpoint d'échange (credential/mTLS) →
   vérification de la politique appelant → cible → jeton court audience = cible → appel
   direct du service cible → vérification locale via `createGatewayVerifier` → audit + trace.
3. **Publication de configuration** : brouillon → validation (routes, services, politiques,
   clés) → révision immuable → chargement atomique par le data plane → audit. Une
   révision invalide est rejetée avec un code catalogué ; un rollback republie une
   révision antérieure.
4. **Rotation/révocation** : nouvelle clé/credential → chevauchement contrôlé → ancienne
   clé révoquée → jetons émis avec l'ancienne clé refusés selon la fenêtre documentée.
5. **Panne amont** : timeout → 504 catalogué ; retries épuisés/disjoncteur ouvert → 503
   catalogué, sans retry sur méthode non idempotente ; l'état et la cause sont visibles
   dans le diagnostic et les métriques.

## 8. Contrats publics et intégration

- `package.json` : `"raiton": { "cli": "./main.console.ts", "artifacts": "./source/artifacts.ts" }`,
  exports explicites (`.`, `./contracts`, `./http/contracts`, `./plugin`, `./artifacts`,
  `./cli`, `./commands/*`, `./adapters/memory`, `./decorators`, `./events`, `./jobs`,
  `./persistence`, `./mcp`, `./agents`, `./studio`, `./graphql`, `./verifier`).
- `source/artifacts.ts` réexporte le plugin et les artefacts montables (`GatewayPlugin`,
  contrôleurs, scheduler de santé, processeur de queue, serveur MCP, handlers CQRS,
  résolveurs) tous `@Hookable()`.
- `GatewayAdapter` : contrat de persistance explicite (services, routes, politiques,
  consommateurs, identités, révisions, journaux d'audit) avec transactions/idempotence
  documentées ; `MemoryGatewayAdapter` pour les tests ; générateur de modèle canonique.
- `GatewayHooks` : points d'extension optionnels pour vault (chiffrement, signature,
  clés), compliance (rétention, audit), auth (vérification externe), IA (résumé/diagnostic),
  sans import statique.
- Erreurs : catalogue stable `GATEWAY_*` avec `docs/errors.md` et `docs/errors.fr.md`,
  messages actionnables, jamais de secret dans un message ou une trace.
- Configuration versionnable, validée au démarrage, sans valeur permissive ; variables
  d'environnement documentées dans `.env.example` sans secret.

## 9. Tests et qualité

- Suite déterministe Bun sous `tests/`, horloge contrôlée, adaptateur mémoire, transport
  amont factice (aucun appel réseau réel), fixtures sans secret.
- Couverture obligatoire : installation/capacités/diagnostic fail-closed ; publication et
  rollback de révision ; routage edge et service ; authentification et traduction
  d'identité ; émission/vérification de jetons (expiration, audience, scopes, rejeu,
  rotation, révocation) ; politiques et refus par défaut ; isolation multi-tenant ;
  hygiène d'en-têtes et anti-SSRF ; résilience (timeout, retries idempotents uniquement,
  disjoncteur) ; échange de jeton et vérification locale ; protection du plan de contrôle ;
  streaming SSE/WebSocket (contrôle à l'ouverture, fermeture à l'expiration) ;
  audit/traces sans secrets et refus si l'audit est indisponible ; surfaces
  REST/GraphQL/MCP/CLI/Studio ;
  `exports.test.ts` et `hookable.test.ts` ; adaptateur mémoire et générateur ORM.
- `bun install`, `bun run typecheck` et `bun test tests` doivent passer depuis
  `raiton-gateway/` sans dépendre de la racine.

## 10. Documentation et vie du dépôt

- `README.md` (anglais, référence) et `README.fr.md` : quick start avec preset de test,
  objectif, capacités, répartition des responsabilités avec Raiton, documentation,
  implémentation livrée, tests, modes de déploiement, principes, licence.
- `docs/` bilingue : architecture, modèle de sécurité, configuration, erreurs ; `AGENTS.md`,
  `llms.txt`, `CHANGELOG.md`, `.env.example`.
- Dépôt `raiton-gateway/` initialisé sur `main` avec le socle conventionnel (package,
  tsconfig, `.gitignore` incluant `specs/` et `.specify/`, skills `speckit-*`,
  `.github/workflows/publish.yml` adapté à `@raiton/gateway`), puis développement sur
  `beta`. Version initiale `0.1.0-beta.0`, incrémentée à chaque publication beta.
- Le catalogue racine (`README.md`, `README.fr.md`, `ROADMAP.md`) est mis à jour pour
  référencer le 29e dossier comme Bolt horizontal de la famille « Application Services &
  DX » (ou famille dédiée « Réseau & Sécurité » à confirmer au moment du plan).

## 11. Décisions prises pour la v1 (appels de l'implémenteur, à corriger)

- **Déploiement** : un paquet, rôles `all` | `control` | `data` ; processus data plane
  `createGatewayDataPlane()` / `raiton-gateway serve` ; rechargement par abonnement/sondage
  de l'adaptateur, événement `gateway.config.published` ou commande `reload`, échange
  atomique de l'instantané.
- **Plan de contrôle** : refus par défaut ; autorisateur explicite obligatoire via
  `GatewayHooks.authorizeControlPlane`, scope `gateway:admin` configurable, montage refusé
  sans autorisateur, mutations auditées.
- **Service → service** : proxy par défaut **et** échange de jeton court pour appel direct
  avec vérification locale ; échange désactivable.
- **Tenant/environnement** : révision par `(tenant, environnement)` ; tenant résolu depuis
  le principal ou l'identité de service, jamais depuis un en-tête client ; un data plane
  peut servir plusieurs tenants avec des instantanés séparés.
- **Politiques** : plusieurs politiques possibles, deny-overrides, intersection des
  contraintes, au moins une autorisation explicite ; publication refusée sans politique.
- **Quotas et disjoncteur** : le contrat d'adaptateur/cache expose des opérations atomiques
  (incrément, bail) pour un état partagé entre réplicas ; l'adaptateur mémoire est
  process-local et documenté comme non partagé ; la production multi-réplicas exige un
  backend partagé.
- **SSRF** : plages privées et DNS internes autorisés pour les amonts enregistrés ;
  boucle locale, link-local, métadonnées et multicast bloqués par défaut ; validation à la
  publication et à la connexion ; boucle locale uniquement en opt-in du preset de test.
- **Audit** : journal des décisions allow/deny dans le socle, jamais désactivé par
  `observability` ; écriture synchrone, stockage indisponible = refus (fail-closed).
- **Auth edge** : hook `GatewayHooks.authenticate`/`authorize` uniquement, aucun import
  statique de `@raiton/auth` ; authentificateur factice dans le preset de test.
- **Streaming** : SSE et WebSocket dans `0.1.0-beta.0`, contrôle à l'ouverture, fermeture
  à l'expiration/durée maximale, pas de retry sur un flux établi.
- **Capacités déclarées / version de contrat** : contrôles à la publication et au
  diagnostic, aucune transformation à l'exécution.

## 12. Ce qui reste à trancher par l'implémentation

- Montage exact des routes catch-all du data plane dans le routeur Raiton et interaction
  avec les contrôleurs du plan de contrôle.
- Format précis des jetons de service (algorithme de signature par défaut, encodage des
  scopes, structure des claims) et taille/stockage du cache anti-rejeu.
- Découpage des fichiers, noms exacts des commandes CQRS, des outils MCP et des commandes
  CLI, détails du générateur ORM.
- Stratégie de santé amont (intervalle, seuils, éjection) et valeurs par défaut sûres.
- Ordre de dérivation des specs SpecKit (une spec socle couvrant les capacités, comme les
  autres Bolts, ou specs séparées par capacité) — par défaut une spec
  `001-gateway-foundation` comme les Bolts existants.
