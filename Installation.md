# Installation

ShareX Manager tourne sur **[Bun](https://bun.sh)**. Deux approches : **développement local** (ci-dessous) ou **production** avec Docker (voir **[Déploiement](Déploiement)**).

## Prérequis

- **Bun 1.3** ou plus récent (runtime, gestionnaire de paquets et CLI ; Node.js n’est pas nécessaire pour le serveur). L’image Docker épingle Bun 1.3.14.
- **Git**.
- Pour la production : **Docker** et **Docker Compose**.

## 1. Cloner et installer

```bash
git clone https://github.com/pedrokarim/sharex-manager.git
cd sharex-manager
bun install
```

## 2. Lancer l’assistant d’installation

```bash
bun run setup
```

L’assistant (qui fonctionne aussi sous Windows) :

- demande l’**URL publique**, le **port** d’écoute et le **mode d’authentification** (`builtin` ou `ascencia`, voir **[Configuration](Configuration)**) ;
- génère `AUTH_SECRET`, puis crée ou complète `.env` (`SHAREX_AUTH_PROVIDER`, `AUTH_SECRET`, `AUTH_URL`, `PORT`, `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_SITE_URL`, et les variables Ascencia ID le cas échéant). Si `.env` doit être modifié, une sauvegarde `.env.bak-<date>` est créée ;
- crée les fichiers de données manquants (`data/*.json`) et `config/uploads.json` ;
- en mode intégré, sur une installation neuve, demande le **premier administrateur**. Seul le hash bcrypt du mot de passe est écrit dans `data/users.json` ; il est importé dans la base d’authentification (`data/auth.db`) au premier démarrage.

Les fichiers de données existants ne sont pas écrasés, sauf avec `--force` (une confirmation est alors demandée en mode interactif).

> 🔒 L’inscription libre est **fermée**. Le premier administrateur vient de `bun run setup` ; il n’existe pas de page d’inscription publique.

### Mode non interactif

Pour une image ou un outil de déploiement :

```bash
bun run cli -- --no-interactive setup \
  --auth builtin \
  --app-url https://sharex.example.com \
  --port 3000 \
  --admin-username admin \
  --admin-password 'un-mot-de-passe-long-et-unique'
```

Pour ne pas laisser le mot de passe dans l’historique du shell, utilisez plutôt `SHAREX_SETUP_ADMIN_USERNAME` et `SHAREX_SETUP_ADMIN_PASSWORD` : ces variables ne servent qu’au bootstrap et ne sont jamais recopiées dans `.env`. Les options Ascencia ID (`--ascencia-issuer`, `--ascencia-client-id`, `--ascencia-client-secret`, `--ascencia-admin-roles`) sont décrites dans **[Configuration](Configuration)**.

## 3. Lancer le serveur de développement

```bash
bun dev
```

Ouvrez l’URL choisie (par défaut <http://localhost:3000>) et connectez-vous sur **/login**.

## Scripts disponibles

| Script | Commande | Rôle |
| --- | --- | --- |
| `dev` | `bun dev` | Serveur de développement (Next.js sous Bun) |
| `build` | `bun run build` | Build de production (`output: standalone`) |
| `start` | `bun start` | Serveur de production (après build) |
| `lint` | `bun run lint` | ESLint |
| `test` | `bun run test` | Tests Vitest |
| `test:coverage` | `bun run test:coverage` | Tests et couverture |
| `setup` | `bun run setup` | Assistant d’installation |
| `cli` | `bun run cli` | CLI du projet (menu interactif) |
| `clean` | `bun run clean` | Supprime `.next`, `node_modules`… |
| `deploy:cron` | `bun run deploy:cron` | Redéploiement par cron (voir **[Déploiement](Déploiement)**) |

> ⚠️ Utilisez `bun run test` et non `bun test` : ce dernier lance le testeur intégré de Bun, pas Vitest.

## Le CLI

`bun run cli` ouvre un menu ; `bun run cli -- -c <commande>` lance directement une commande, `--no-interactive` désactive les questions.

| Commande | Rôle |
| --- | --- |
| `setup` | Configuration initiale (voir plus haut) |
| `users` | Gestion de `data/users.json` (`add`, `list`, `delete`) |
| `logs` | Journaux du système (`list`, `search`, `clear`, `stats`, `live`) |
| `files` | Fichiers sécurisés et favoris (`secure` / `star`, `add` / `remove` / `list`) |
| `clean` | Nettoyage du projet |
| `deploy-cron` | Déploiement pull-based |
| `migrate-passwords` | Migration des mots de passe vers bcrypt |

`data/users.json` n’est importé dans la base d’authentification que tant qu’elle ne contient aucun compte : `users add` sert donc à préparer un administrateur **avant le premier démarrage**. Une fois l’application lancée, les comptes se gèrent depuis **Administration → Utilisateurs**.

Pour réinitialiser le mot de passe d’un compte existant :

```bash
bun scripts/auth-set-password.ts <username> [mot-de-passe]
```

Sans mot de passe, un mot de passe fort est généré et affiché ; les sessions du compte sont fermées.

➡️ Étape suivante : **[Configuration](Configuration)**.
