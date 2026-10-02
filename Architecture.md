# Architecture

Le dépôt est un **monorepo** à deux produits versionnés indépendamment : le **serveur** (application Next.js à la racine) et l’application **mobile** (`sharex-mobile/`).

## Stack

| Domaine | Techno |
| --- | --- |
| Framework | **Next.js 16.3** (App Router, Turbopack, `output: standalone`), **React 19** |
| Runtime, paquets, scripts | **Bun** (dont `bun:sqlite`) |
| Authentification | **better-auth** (identifiant et mot de passe, hash bcrypt), **Ascencia ID** en OIDC en option |
| Interface | **Tailwind CSS 4**, **shadcn/ui** et Radix, **Framer Motion**, icônes Lucide |
| Images | **Sharp** (miniatures, traitements) |
| Vidéo et voix (Clip Studio) | **Mediabunny** (export MP4 dans le navigateur), **Piper** (synthèse vocale locale) |
| Validation | **Zod 4** |
| État et données côté client | TanStack Query et Table, Jotai, Zustand, `nuqs` |
| Données | **fichiers JSON** et **SQLite** (`bun:sqlite`) dans `data/` |
| Langage | **TypeScript 7** |
| Tests | **Vitest** et Testing Library |
| Mobile | **Expo 54**, React Native 0.81 |

## Stockage des données

Pas de base de données externe. Tout vit sous `data/` :

- **SQLite** : `auth.db` (comptes et sessions better-auth), `albums.db`, `logs.db`, `themes.db` (thème global) ;
- **JSON** : `api-keys.json`, `history.json`, `secure-files.json` (fichiers privés), `starred-files.json`, `deletion-tokens.json`, `geo-cache.json`, et `users.json` (comptes préparés par `bun run setup` ou le CLI, importés dans `auth.db` tant qu’elle est vide).

Les fichiers envoyés sont sur disque dans `uploads/` (ou `UPLOAD_PATH`), les miniatures dans `uploads/thumbnails/`. La configuration d’upload est dans `config/uploads.json`. Les modules gardent leurs données dans `modules/<nom>/data/`.

## Structure du projet

| Dossier | Rôle |
| --- | --- |
| `src/app/` | App Router : pages (groupes `(app)`, `(catalog)`, `(marketing)`, `(tools)`), `img-handler/` et routes `api/` |
| `src/components/` | Composants React (`ui/` = shadcn/ui, `gallery/`, `albums/`, `api-keys/`, `modules/`, `sidebar/`, `front/` pour le socle des pages publiques, `filters/` et `skeletons/` pour les barres de filtres et les gabarits de chargement…) |
| `src/lib/` | Logique serveur et utilitaires : `auth.ts`, `api-guard.ts`, `upload.ts`, `modules/`, `i18n/`, `theme/`, `sse.ts`, `utils/` (SQLite)… |
| `src/hooks/`, `src/store/` | Hooks React, stores client |
| `src/types/`, `src/schemas/` | Types, schémas Zod |
| `src/actions/`, `src/utils/`, `src/assets/` | Server Actions, utilitaires, ressources |
| `src/config/theme.ts`, `theme-palettes.ts` | Thème par défaut et palettes proposées dans **Thème global** |
| `src/proxy.ts` | Proxy Next.js (en-têtes, routes publiques) |
| `src/instrumentation.ts` | Démarrage : schéma better-auth, import des comptes, chargement des modules |
| `modules/` | Modules (voir **[Modules](Modules)**) |
| `cli/` | CLI Bun (`index.ts` et `commands/` : `setup`, `users`, `logs`, `files`, `clean`, `deploy-cron`…) |
| `scripts/` | Maintenance (`auth-set-password.ts`, `auth-migrate.ts`) et release |
| `tests/` | Tests Vitest |
| `public/` | Fichiers statiques |
| `config/` | Réglages d’exécution (`uploads.json`) |
| `data/`, `uploads/` | Données et fichiers à l’exécution (non versionnés) |
| `docs/` | Documentation et captures |
| `docs/website/` | Site GitHub Pages |
| `sharex-mobile/` | Application Android (voir **[Application mobile](Application-mobile)**) |

## Démarrage du serveur

`src/instrumentation.ts` s’exécute une fois au démarrage : il crée ou migre le schéma better-auth dans `data/auth.db`, importe `data/users.json` si la base ne contient aucun compte, puis charge les modules en arrière-plan (sans bloquer les premières requêtes).

## Routage et contrôle d’accès

- Il n’y a pas de `middleware.ts` : Next.js 16 utilise `src/proxy.ts`. Ce proxy laisse **tout passer, par conception** : il voit aussi le domaine d’images et les fichiers de `public/`, et une restriction à ce niveau les couperait. Les routes d’envoi (`/api/upload`, `/api/modules/<nom>/upload`) en sont exclues, pour éviter la limite de 10 Mo du proxy sur les corps de requête.
- Les **pages** de l’espace applicatif (groupe `(app)`) exigent une session dans leur layout ; le menu Administration n’est affiché qu’aux administrateurs, et les données d’administration sont protégées côté API.
- Chaque **route d’API** se protège elle-même (garde `requireAccess` de `src/lib/api-guard.ts` ou contrôle de session), et le test `tests/security/routes.test.ts` échoue si une route n’a aucun contrôle. Détails dans **[Référence API](Référence-API)**.
- La **confidentialité des fichiers** se décide fichier par fichier : publics par défaut, privés s’ils figurent dans `data/secure-files.json` (vérifié par `/img-handler` et `/api/thumbnails`).
- Les rôles (`admin`, `user`) sont portés par la session better-auth. En mode Ascencia ID, le rôle `admin` vient de `ASCENCIA_ADMIN_ROLES`.

## Versions

Le serveur (`package.json`, tags `server-vX.Y.Z`, `CHANGELOG.md`) et l’application mobile (`sharex-mobile/app.json`, tags `mobile-vX.Y.Z`, `sharex-mobile/CHANGELOG.md`) ont des versions SemVer indépendantes ; les modules de `modules/` suivent la version du serveur. La politique complète est dans [`docs/versioning.md`](https://github.com/pedrokarim/sharex-manager/blob/main/docs/versioning.md).
