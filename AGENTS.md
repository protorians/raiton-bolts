# AGENTS.md — Raiton Bolts (racine)

## Mission

Ce dépôt regroupe des packages **indépendants** publiés sur npm sous le scope `@raiton/*`. Ces packages sont des **Bolts** (horizontaux, réutilisables) ou des **Kits** (verticaux, assemblés pour un domaine).
**Ce n'est pas un monorepo, ni un workspace Bun/npm/pnpm.** Il n'y a volontairement :

- ni `package.json` à la racine ;
- ni lockfile à la racine ;
- ni `node_modules` partagé ou hoisté ;
- ni résolution croisée par chemin local.

Chaque dossier de package (`raiton-*`) est un projet autonome : son propre `package.json`, son propre lockfile, ses propres `node_modules`, ses propres scripts.

## Langues de la documentation

Toute documentation livrée — celle de la racine comme celle de chaque package — est **bilingue anglais + français**. **L'anglais est la langue par défaut.**

| Élément | Fichier anglais (défaut) | Fichier français |
|---|---|---|
| README de la racine | `README.md` | `README.fr.md` |
| README d'un package | `README.md` | `README.fr.md` |
| Guide ou référence | `docs/<nom>.md` | `docs/<nom>.fr.md` |
| Catalogue d'erreurs | `docs/errors.md` | `docs/errors.fr.md` |
| README d'exemple | `examples/<nom>/README.md` | `examples/<nom>/README.fr.md` |

Règles :

- **Le fichier sans suffixe est toujours en anglais.** Un `README.md` ou un `docs/<nom>.md` rédigé en français est une erreur de revue.
- **Le français est une traduction obligatoire** et porte le suffixe `.fr` : `README.fr.md`, `docs/<nom>.fr.md`.
- **`README.en.md` est interdit** : l'anglais occupe déjà `README.md`. Un package qui publie encore `README.en.md` avec un `README.md` français doit permuter les fichiers (contenu anglais → `README.md`, contenu français → `README.fr.md`), puis supprimer `README.en.md`.
- Une autre langue est **optionnelle** et suit le suffixe ISO 639-1 (`README.es.md`, `docs/<nom>.de.md`). Elle ne remplace jamais l'anglais ni le français.
- Les deux versions décrivent **le même contenu** : toute modification d'une version met à jour l'autre **dans le même commit**. Une section présente d'un seul côté est une erreur de revue.
- Chaque documentation commence par un **sélecteur de langue** vers la variante opposée : `**English** | [Français](./README.fr.md)` dans `README.md`, `[English](./README.md) | **Français**` dans `README.fr.md`. Même principe pour `docs/`.
- Le **README anglais est la référence** : c'est lui que lisent npm, GitHub et les moteurs de recherche. `README.fr.md` en est la traduction fidèle, jamais un résumé.
- Le français reste la langue de référence des **specs SpecKit** (non versionnées), de la constitution et des messages par défaut du produit ; le code (identifiants, commentaires, JSDoc) et la documentation publique sont en anglais.

Un package dont la documentation n'est pas bilingue ne peut pas passer en `main`.

## Créer un nouveau Bolt ou Kit

Un nouveau dossier `raiton-*` est un **dépôt Git autonome** avec ses propres branches, son propre pipeline et ses propres artefacts. Les règles ci-dessous s'appliquent à sa création. Elles ne se substituent pas à la règle d'or d'isolation ; en cas de conflit, l'isolation prime.

### Règles obligatoires

#### 1. `specs/` et `.specify/` ne sont jamais versionnés

Le package utilise SpecKit localement, mais `specs/` et `.specify/` **ne doivent pas être suivis par Git**. Ils doivent figurer dans le `.gitignore` du package :

```gitignore
# SpecKit — local uniquement, jamais publié ni versionné
specs/
.specify/
```

- `.specify/` contient la constitution, les templates, les scripts et les métadonnées d'intégration (`.specify/memory/constitution.md`, `.specify/templates/`, `.specify/scripts/`, `.specify/init-options.json`, …).
- `specs/` contient les spécifications de travail (`specs/NNN-<slug>/spec.md`, `plan.md`, `tasks.md`, `checklists/requirements.md`, annexes).
- Ces deux dossiers restent nécessaires au cycle SpecKit, mais ne sont **ni commités, ni publiés sur npm, ni inclus dans `files`**.
- Seuls les skills SpecKit (ci-dessous) sont versionnés.

#### 2. Les skills SpecKit sont versionnés dans `.agents/skills/`

Le package doit embarquer l'ensemble des skills SpecKit dans `.agents/skills/`, avec un `SKILL.md` par skill :

```text
.agents/skills/speckit-analyze/SKILL.md
.agents/skills/speckit-checklist/SKILL.md
.agents/skills/speckit-clarify/SKILL.md
.agents/skills/speckit-constitution/SKILL.md
.agents/skills/speckit-converge/SKILL.md
.agents/skills/speckit-implement/SKILL.md
.agents/skills/speckit-plan/SKILL.md
.agents/skills/speckit-specify/SKILL.md
.agents/skills/speckit-tasks/SKILL.md
```

Le contenu de référence est celui de `raiton-auth/.agents/skills/`. Ces fichiers sont versionnés et font partie de la convention du package.

Le cycle de travail attendu est celui de `raiton-auth` :

```text
speckit-specify → speckit-clarify → speckit-plan → speckit-tasks
→ speckit-implement → speckit-analyze
```

La constitution (`.specify/memory/constitution.md`, non versionnée) est adaptée à l'objectif du package : principes non négociables, exigences techniques, workflow de développement, portes de qualité et gouvernance. La numérotation des specs est séquentielle : `001-<name>-foundation`, `002-...`, etc.

#### 3. Le workflow de publication est obligatoire

Chaque package doit avoir un `.github/workflows/publish.yml`, versionné, adapté au nom exact du package. Il publie sur npmjs depuis les branches `alpha`, `beta` et `main`, et crée un tag et une GitHub Release à chaque version réellement publiée.

Le workflow de référence est `raiton-auth/.github/workflows/publish.yml`. Il doit conserver au minimum :

- **Déclencheurs** : `push` sur `alpha`, `beta`, `main`, `push` de tags `v*`, `release: published`, et `workflow_dispatch` avec un input `dist-tag` (`latest`, `beta`, `alpha`, `next`).
- **Permissions** : `contents: read` et `id-token: write` pour la publication avec provenance ; `contents: write` pour le job de release.
- **Vérifications avant publication** : `bun install --frozen-lockfile`, `bun run typecheck`, `bun test tests`, puis vérification que le tag `v*` correspond à la version de `package.json`.
- **Dist-tags npm** : `main` → `latest`, `beta` → `beta`, `alpha` → `alpha`, version prerelease (`x.y.z-*`) → `next`.
- **Publication** : `npm publish --access public --provenance --tag <dist-tag>`, avec `NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}`.
- **Idempotence** : si la version exacte est déjà publiée sur npm (`npm view "@raiton/<name>@$VERSION" version`), la publication est ignorée.
- **Release et tag** : après une publication réelle, création d'un tag (`v<version>`) et d'une GitHub Release avec notes générées. Les versions prerelease sont marquées `--prerelease`.
- **Concurrence** : `group: publish-${{ github.ref }}` avec `cancel-in-progress: false`.

Le nom du package (`@raiton/<name>`) doit être remplacé partout dans le workflow ; ne jamais copier le workflow de `raiton-auth` sans adapter `@raiton/auth`.

#### 4. Cycle de branches

Chaque package est un dépôt Git indépendant. Le cycle de publication est le suivant :

| Branche | Rôle | Dist-tag npm | Version |
|---|---|---|---|
| `alpha` | Prototypes précoces, usage interne | `alpha` | `x.y.z-alpha.N` |
| `beta` | **Branche de travail et de validation — obligatoire** | `beta` | `x.y.z-beta.N` |
| `main` | Branche stable, publiée après satisfaction | `latest` | `x.y.z` |

Déroulé obligatoire :

1. **Initialiser sur `main`** : premier commit, `package.json`, `tsconfig.json`, skills SpecKit, workflow de publication, structure minimale.
2. **Basculer sur `beta`** et y pousser tout le développement. C'est la branche sur laquelle le package est poussé et validé.
3. **Valider sur `beta`** : `bun install`, `bun run typecheck`, `bun test tests`, revue de la spec et test d'intégration réel.
4. **Après satisfaction uniquement**, fusionner/pousser `beta` → `main`.
5. Le push sur `main` déclenche la publication stable (`latest`) et la création du tag/release stable.

Règles :

- Ne jamais pousser de travail en cours directement sur `main`.
- `beta` est la branche de référence tant que le package n'est pas satisfaisant.
- `alpha` est optionnel ; il sert aux prereleases précoces ou aux tests d'intégration aval.
- Chaque push qui publie une **nouvelle** version produit un tag et une release ; un push qui rejoue une version déjà publiée ne crée rien.
- Les versions prerelease doivent être incrémentées à chaque push sur `alpha` ou `beta` (`-alpha.N`, `-beta.N`, `-rc.N`, …), sinon npm refuse la version et le workflow l'ignore.

### Conventions héritées de `raiton-auth`

`raiton-auth` sert de référence structurelle. Toutes ces conventions ne s'appliquent pas à tous les packages : la colonne « Application » indique quand les reprendre. En cas de doute, reproduire la structure de `raiton-auth` et l'adapter à l'objectif du package.

#### Arborescence de référence

| Élément | Rôle | Application |
|---|---|---|
| `package.json` | Manifeste npm, exports, scripts, dépendances | Obligatoire |
| `tsconfig.json` | Compilation/typecheck strict, sans émission | Obligatoire |
| `bun.lock` | Lockfile propre au package | Obligatoire |
| `.gitignore` | Exclusions standard + `specs/` et `.specify/` | Obligatoire |
| `.agents/skills/speckit-*` | Skills SpecKit versionnés | Obligatoire |
| `.github/workflows/publish.yml` | Publication npm et releases | Obligatoire |
| `source/index.ts` | Baril public du package | Obligatoire |
| `source/` | Implémentation TypeScript | Obligatoire |
| `tests/` | Tests Bun (`*.test.ts`, `helpers.ts`) | Obligatoire |
| `README.md` | Documentation anglaise — langue par défaut | Obligatoire |
| `README.fr.md` | Traduction française du README | Obligatoire |
| `main.console.ts` | Entrée CLI intégrée à `bun raiton <package> ...` | Si CLI Raiton |
| `source/bin/` | Binaire autonome `raiton-<package>` | Si CLI autonome |
| `source/commands/` | Commandes `RaitonCommand` | Si CLI |
| `source/cli/` | Runtime, service et prompts CLI | Si CLI |
| `source/types.ts` | Contrats, types et modèle de domaine | Recommandé |
| `source/errors.ts` | Erreurs et codes stables | Recommandé |
| `source/config.ts` | Configuration, valeurs par défaut, validation | Recommandé |
| `source/kernel.ts` | Kernel/runtime, services et santé | Recommandé |
| `source/services/` | Logique métier par capacité | Recommandé |
| `source/adapters/` | Adaptateur mémoire (tests) et adaptateurs de référence | Si persistance |
| `source/controllers/` | Surface REST | Si HTTP |
| `source/http/` | Contrats HTTP/OpenAPI schema-first | Si HTTP |
| `source/cqrs/` | Commandes, requêtes et handlers | Si CQRS |
| `source/persistence/` | Modèle canonique et générateur ORM | Si ORM |
| `source/graphql/` | Resolvers optionnels | Si GraphQL |
| `source/plugin.ts` | Plugin Raiton idempotent | Si intégration framework |
| `source/artifacts.ts` | Baril des artefacts exposés à l'Artifact Bridge Raiton | **Prioritaire** dès qu'un plugin ou un artefact montable existe |
| `source/events.ts` | Événements métier | Si événements |
| `source/jobs.ts` | Jobs et tâches planifiées | Si queues/scheduler |
| `source/decorators.ts` | Décorateurs publics (`@Tenant`, `@Can`, …) | Selon l'API |
| `source/verifiers.ts` | Vérificateurs délégués au framework | Selon l'API |
| `docs/errors.md` + `docs/errors.fr.md` | Catalogue d'erreurs bilingue | Si erreurs publiques |
| `docs/` | Guides et références bilingues (anglais par défaut, `.fr.md` pour le français) | Recommandé |
| `examples/` | Exemples d'intégration | Recommandé |
| `AGENTS.md` (Bolt ou Kit) | Invariants et commandes du Bolt ou Kit | Recommandé pour un Bolt ou Kit complexe |
| `CHANGELOG.md` | Journal des versions | Recommandé |
| `llms.txt` | Résumé destiné aux agents | Recommandé |
| `.env.example` | Variables d'environnement attendues, sans secret | Recommandé |

Le package n'a pas à créer de sous-dossier dont il n'a pas besoin (ni `controllers/`, ni `graphql/`, ni `persistence/`, … si la capacité n'existe pas). Inversement, un package sans CLI n'a ni `main.console.ts`, ni `bin`, ni `source/commands/`.

#### `package.json`

Conventions observées dans `raiton-auth` et confirmées par les packages plus récents :

- `"name": "@raiton/<name>"` et `"version"` en SemVer.
- `"type": "module"`.
- `"main"` et `"types"` pointent vers `./source/index.ts` : le package publie la source TypeScript directement, sans étape de build.
- `"exports"` est une carte explicite de sous-chemins publics. Exposer uniquement ce qui est contractuel (`.`, `./contracts`, `./plugin`, `./cli`, `./commands/*`, …) ; jamais un fichier interne arbitraire.
- `"files"` est une liste blanche : `source`, points d'entrée, `README.md`, `README.fr.md`, `docs`, et éventuellement `CHANGELOG.md`, `llms.txt`, `AGENTS.md`, `examples`. Ne jamais y mettre `tests`, `specs`, `.specify`, `node_modules`.
- `"scripts"` : au minimum `"test": "bun test tests"` et `"typecheck": "tsc --noEmit -p tsconfig.json"`.
- `"dependencies"` : dépendances d'exécution réellement importées (ex. `commander`, `inquirer`, `reflect-metadata`).
- `"devDependencies"` : `@types/bun`, `raiton`, `typescript`.
- `"peerDependencies"` : `raiton` (et les packages `@raiton/*` optionnels). Les intégrations optionnelles vont dans `peerDependenciesMeta` avec `optional: true`.
- `"engines"` : `{ "bun": ">=1.4.0" }`.
- `"license": "MIT"`, plus `repository`, `homepage` et `bugs` vers `github.com/protorians/raiton-<package>`.
- `"bin"` si le package expose un binaire autonome.
- `"raiton"` avec `cli` et/ou `artifacts` si le package s'intègre au framework (`main.console.ts`, `source/artifacts.ts`). Tout Bolt qui expose un plugin ou des artefacts montables déclare `"artifacts": "./source/artifacts.ts"` : c'est le chemin d'intégration privilégié (voir [Artifact Bridge](#artifact-bridge)).

Si le package ajoute une étape de build, `main`, `types`, `exports` et `files` doivent pointer vers les artefacts générés, et le workflow doit lancer le build avant `npm publish`. Le principe reste : **aucun fichier publié ne doit manquer à l'appel**.

#### `tsconfig.json`

Configuration de référence :

- `target: "ES2023"`, `module: "ESNext"`, `moduleResolution: "Bundler"`, `lib: ["ES2023", "DOM"]`, `types: ["bun"]`.
- `strict: true`, `esModuleInterop: true`, `skipLibCheck: true`, `forceConsistentCasingInFileNames: true`.
- `experimentalDecorators: true`, `emitDecoratorMetadata: true`, `useDefineForClassFields: false`.
- `resolveJsonModule: true`, `allowImportingTsExtensions: true`, `noEmit: true`.
- `paths` uniquement pour les sous-chemins du framework `raiton/*` résolus depuis `./node_modules/raiton`. **Jamais** d'alias `paths` vers `@raiton/*` ou vers `../raiton-*`.
- `include: ["source", "tests", "main.console.ts"]`, `exclude: ["node_modules", "build", ".raiton"]`.

#### Artifact Bridge

L'**Artifact Bridge** est le chemin d'intégration **privilégié et par défaut** d'un Bolt dans une application Raiton. Un Bolt expose ses artefacts au framework ; il n'exige jamais un montage manuel côté consommateur.

- `package.json` déclare le point d'entrée du bridge :

  ```json
  "raiton": {
    "artifacts": "./source/artifacts.ts"
  }
  ```

- `source/artifacts.ts` est le baril **unique** des artefacts montables. Selon les capacités du Bolt, il réexporte au minimum le plugin (`export {XPlugin, xHealth} from "./plugin.ts"`) puis, lorsqu'ils existent : contrôleurs REST, jobs et schedulers, processeurs de queue, handlers CQRS, événements, resolvers et contrats GraphQL, serveurs MCP, outils d'agents et ressources Studio.
- Les artefacts montables (contrôleurs, handlers CQRS, resolvers GraphQL, serveurs MCP, schedulers et processeurs de queue) sont décorés `@Hookable()` : une application peut les observer avec `@HookFor(...)` et `@Before`/`@After`/`@Around`/`@OnError` sans modifier le code du Bolt. Chaque package livre un test `hookable.test.ts` qui vérifie cette invariante.
- Le consommateur ne monte rien à la main : `source/main.ts` reste neutre (pas de `app.register(new XPlugin())`, pas de contrôleur monté manuellement). Le bridge découvre le plugin et ses artefacts depuis le `package.json` du Bolt.
- Le bridge est **idempotent** : chaque artefact exporté est découvert une seule fois et ne duplique ni route, ni job, ni table, ni abonnement. Un artefact non montable n'est pas exporté par `source/artifacts.ts`.
- L'API programmatique (`source/plugin.ts`, sous-chemin `./plugin`) reste disponible pour les intégrations hors bridge, mais les exemples, les tests d'intégration et le README documentent **d'abord** le bridge.
- `source/artifacts.ts` est publié via le champ `files` (`source`) et n'importe que des modules eux-mêmes publiés.
- Tests : `exports.test.ts` doit vérifier que `source/artifacts.ts` se résout et expose le plugin ; un test d'intégration doit vérifier le montage par le bridge (route joignable, job enregistré, handler actif) **sans enregistrement manuel**.

#### Implémentation et API publique

- `source/index.ts` réexporte l'API publique dans un ordre stable : types/erreurs/config, kernel, plugin, décorateurs, adaptateurs, services, CQRS, contrôleurs, jobs, CLI, GraphQL.
- L'intégration framework passe par l'[Artifact Bridge](#artifact-bridge) : `source/artifacts.ts` réexporte le plugin et les artefacts montables, et le consommateur ne les monte pas à la main.
- Chaque capacité est activable/désactivable indépendamment ; une capacité désactivée ne monte ni route, ni table, ni commande, ni dépendance d'exécution.
- Les erreurs exposent des codes stables et un catalogue bilingue.
- Les secrets ne sont jamais journalisés ni inclus dans les fixtures ; les valeurs par défaut permissives sont interdites.
- Les primitives Raiton (events, queues, CQRS, GraphQL, auth, crypto, ORM) sont consommées, jamais réimplémentées.
- La persistance est ORM-agnostique : contrat d'adaptateur explicite + adaptateur mémoire pour les tests. Aucun ORM imposé au cœur.
- La CLI, si elle existe, est disponible en interactif et non interactif, produit une sortie lisible et une sortie JSON, utilise des codes de sortie stables et refuse les opérations destructrices sans confirmation.

#### Tests, documentation et qualité

- Tests dans `tests/`, nommés `*.test.ts`, avec un `helpers.ts` partagé. Couvrir l'API publique (`exports.test.ts`), les parcours principaux, les erreurs et les cas limites.
- `bun install`, `bun run typecheck` et `bun test tests` doivent passer dans le dossier du package, sans dépendre de la racine du dépôt.
- Documentation bilingue, anglais par défaut : `README.md` et `docs/*.md` en anglais, `README.fr.md` et `docs/*.fr.md` en français, contenu aligné. Voir [Langues de la documentation](#langues-de-la-documentation). Le français reste la langue de référence pour les specs et les messages par défaut du produit.
- Le README de référence contient : quick start, objectif, capacités, répartition des responsabilités avec Raiton, documentation, implémentation livrée, tests, modes de déploiement, principes et licence.
- Aucun secret en clair dans le code, les logs, les fixtures ou les exemples.
- Toute rupture de contrat est documentée : guide de migration, changelog et version SemVer adaptée.

### Checklist de création d'un Bolt ou Kit

- [ ] Dépôt Git indépendant initialisé sur `main`.
- [ ] `specs/` et `.specify/` présents localement mais **absents du suivi Git** et du champ `files`.
- [ ] Les skills `speckit-*` sont présents et versionnés dans `.agents/skills/`.
- [ ] `.github/workflows/publish.yml` présent, adapté au nom `@raiton/<name>`, avec `alpha`/`beta`/`main`, dist-tags, provenance et création de tag/release.
- [ ] `package.json` déclare `"raiton": { "artifacts": "./source/artifacts.ts" }` et le baril réexporte le plugin et les artefacts montables (contrôleurs, jobs, CQRS, GraphQL, MCP, Studio).
- [ ] Le Bolt est monté par l'Artifact Bridge dans les tests et les exemples, sans enregistrement manuel.
- [ ] Le package a transité par `beta` avant tout push sur `main`.
- [ ] `package.json`, `tsconfig.json`, `bun.lock`, `.gitignore` et `source/index.ts` présents.
- [ ] `tests/` passe avec `bun test tests` ; `bun run typecheck` passe.
- [ ] `README.md` et `README.fr.md` présents, documentation des erreurs si l'API en expose.
- [ ] `README.md` en anglais (langue par défaut), `README.fr.md` en français, contenu aligné et sélecteur de langue ; aucun `README.en.md`.
- [ ] Aucune dépendance `@raiton/*` locale : uniquement des versions publiées sur npmjs.
- [ ] Le package s'installe, se teste et se publie seul, sans la racine du dépôt.

## Règle d'or — communication inter-packages

Un package ne consomme un autre package **que** comme une dépendance npm publiée, déclarée par version sémantique dans son `package.json` et résolue depuis le registre npmjs.

```jsonc
// ✅ Correct — dépendance publiée sur npmjs
{
  "dependencies": {
    "@raiton/ai": "^0.3.0"
  }
}
```

```jsonc
// ❌ Interdit — contourne l'isolation des dépendances
{
  "dependencies": {
    "@raiton/ai": "workspace:*",
    "@raiton/ai": "workspace:^",
    "@raiton/ai": "file:../raiton-ai",
    "@raiton/ai": "link:../raiton-ai",
    "@raiton/ai": "portal:../raiton-ai",
    "@raiton/ai": "git+https://github.com/protorians/raiton-ai.git"
  }
}
```

### Interdictions explicites

1. **Jamais `workspace:*`** ni aucune autre forme du protocole `workspace:`.
2. **Jamais** `file:`, `link:`, `portal:`, chemin relatif (`../raiton-*`), tarball local, ou URL Git pour une dépendance `@raiton/*`.
3. **Jamais** `npm link`, `bun link`, symlink manuel ou `overrides`/`resolutions` pointant vers un dossier local.
4. **Jamais** d'import traversant les frontières de package :
   - interdit : `import { x } from "../raiton-ai/source/..."`
   - interdit : alias `tsconfig` (`paths`) vers le `source/` d'un autre package ;
   - autorisé : uniquement le nom du package et ses sous-chemins **exportés** (`@raiton/ai`, `@raiton/ai/contracts`, …).
5. **Jamais** compter sur le hoisting ou sur le `node_modules` d'un autre package. Ce qui n'est pas déclaré dans le `package.json` du package courant ne doit pas être importé.
6. **Jamais** de dépendance implicite à la racine du dépôt : un package doit pouvoir être cloné, installé et testé seul.

## Déclarer une dépendance inter-packages

| Cas | Emplacement | Exemple |
|---|---|---|
| Intégration optionnelle (plugin, adaptateur, hook) | `peerDependencies` + `peerDependenciesMeta.optional` | `"@raiton/vault": "^0.0.1"` |
| Besoin réel d'exécution (API importée systématiquement) | `dependencies` | `"@raiton/ai": "^0.3.0"` |
| Uniquement pour compiler/tester localement | `devDependencies` | `"@raiton/vault": "^0.0.1"` |

Règles :

- La version doit correspondre à une version **réellement publiée** sur npmjs (`npm view @raiton/<name> version`).
- Respecter le SemVer : `^` pour les API stables, version exacte ou plage explicite pour les packages `0.x` lorsque l'API bouge.
- Un package consommé uniquement de façon optionnelle doit rester **optional** dans `peerDependenciesMeta`, avec un fallback propre si absent.
- Ne jamais dupliquer dans `dependencies` ce qui est déjà un `peerDependency` du framework (`raiton`).

## Installer et itérer

```bash
# Dans le dossier du package consommateur — installation depuis npmjs uniquement
cd raiton-compliance
bun add @raiton/vault@^0.0.1
bun install
```

- Chaque package utilise ses propres commandes : `bun install`, `bun run typecheck`, `bun test tests`.
- Pour tester une évolution entre deux packages, **publier une prerelease sur npmjs** (`0.0.0-next.N`, `0.0.0-rc.N`, etc.), l'installer normalement, puis remplacer par la version stable après publication.
- Il est interdit de « bricoler » une résolution locale temporaire non publiée : si ce n'est pas sur npmjs, ce n'est pas installable.

## Ordre de publication

Les packages forment un graphe de dépendances. Une modification qui touche un package consommé par d'autres impose :

1. publier le package amont sur npmjs (version SemVer adaptée) ;
2. mettre à jour la plage de version dans chaque package aval ;
3. réinstaller et rejouer `typecheck` + tests dans chaque package aval ;
4. ne jamais publier un package aval qui référence une version amont inexistante.

## Vérifications avant commit / PR

Depuis la racine :

```bash
# Aucun protocole workspace, chemin local ou tarball local
grep -rnE '"(workspace:|file:|link:|portal:)' \
  --include=package.json --exclude-dir=node_modules .

# Aucune dépendance @raiton/* déclarée par URL Git ou HTTP
grep -rnE '"@raiton/[^"]+"\s*:\s*"(git|https?)' \
  --include=package.json --exclude-dir=node_modules .

# Aucun import relatif traversant les packages
grep -rnE 'from\s+["'"'"']\.\./raiton-' \
  --include='*.ts' --include='*.tsx' --exclude-dir=node_modules .
```

Dans le dépôt Git de chaque package — vérifications structurelles :

```bash
# specs/ et .specify/ ne doivent jamais être suivis
if git ls-files | grep -qE '^(specs|\.specify)/'; then
  echo "specs/ ou .specify/ est versionné : à retirer du suivi Git" >&2
  exit 1
fi

# Artefacts obligatoires d'un nouveau Bolt ou Kit
test -d .agents/skills/speckit-specify
test -f .github/workflows/publish.yml
test -f README.md
test -f README.fr.md
test -f source/index.ts

# Artifact Bridge — un Bolt qui expose un plugin déclare son point d'entrée
if test -f source/plugin.ts && ! grep -q '"artifacts"' package.json; then
  echo "source/plugin.ts présent sans raiton.artifacts : exposer le Bolt via l'Artifact Bridge" >&2
  exit 1
fi

# Documentation bilingue — l'anglais occupe README.md, README.en.md est interdit
if test -f README.en.md; then
  echo "README.en.md est interdit : l'anglais doit être dans README.md" >&2
  exit 1
fi

# Branche de travail : beta pendant le développement, main uniquement après validation
git branch --show-current
```

Dans chaque package touché :

```bash
bun install          # doit résoudre depuis npmjs
bun run typecheck
bun test tests
```

Checklist :

- [ ] Aucune occurrence de `workspace:`.
- [ ] Aucune dépendance `@raiton/*` en `file:`, `link:`, `portal:`, chemin relatif ou Git.
- [ ] Aucune dépendance non déclarée (pas de hoisting implicite).
- [ ] Aucun import profond hors sous-chemins `exports`.
- [ ] Version amont publiée et plage SemVer cohérente.
- [ ] Le package s'installe et se teste seul, sans la racine du dépôt.
- [ ] `specs/` et `.specify/` ne sont pas suivis par Git.
- [ ] Les skills `speckit-*` sont versionnés dans `.agents/skills/`.
- [ ] `.github/workflows/publish.yml` est présent et adapté à `@raiton/<name>`.
- [ ] Le Bolt est consommé via l'Artifact Bridge (`raiton.artifacts`) et non par un montage manuel.
- [ ] Le développement a été poussé sur `beta` ; `main` ne reçoit que la version validée.
