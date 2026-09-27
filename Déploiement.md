# Déploiement

La production se fait avec **Docker** (image Bun, sortie Next.js `standalone`). Un **redéploiement par cron** (pull-based) est aussi disponible.

## Avec Docker Compose

```bash
git clone https://github.com/pedrokarim/sharex-manager.git
cd sharex-manager
bun run setup            # crée .env et config/uploads.json, et le premier admin
docker compose up -d --build
```

Au démarrage, le conteneur crée le schéma better-auth dans `data/auth.db` et importe le premier administrateur depuis `data/users.json` : un volume `data/` vierge suffit.

> ⚠️ Renseignez `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_IMAGE_DOMAIN`, `NEXT_PUBLIC_APP_DOMAIN` et `NEXT_PUBLIC_SITE_URL` dans `.env` **avant** le build : ils sont figés dans le bundle client et transmis en `--build-arg`. Sans valeur, `docker-compose.yml` retombe sur les domaines de l’instance de démonstration (`ascencia.re`).

### Points clés du `docker-compose.yml`

- Service `sharex-manager`, build `target: runner`, commande `bun server.js`.
- Port publié **uniquement sur `127.0.0.1`** (`127.0.0.1:${PORT:-3000}`) : un reverse proxy (Nginx) est le seul point d’entrée.
- `env_file: .env`, plus `PORT`, `NODE_ENV=production`, `AUTH_SECRET`, `AUTH_URL`, les `NEXT_PUBLIC_*` et `TZ=Europe/Paris`.
- `restart: unless-stopped`, `user: "${UID:-1000}:${GID:-1000}"`.
- **Volumes persistants** :
  - `./config`, `./uploads`, `./data` ;
  - `./module-data/ai-image-gen` et `./module-data/clip-studio` (données des modules : images générées, projets, médias, exports) ;
  - `./codex-home` (session de Codex CLI pour AI Image Gen et l’assistant de Clip Studio) ;
  - cache `next-cache`.

### L’image

- Bun **épinglé** (1.3.14) : Next.js 16.3 ne se construit pas avec un Bun plus ancien.
- **Codex CLI** épinglé, avec son bac à sable `bwrap`, pour les modules. Connexion initiale, une fois : `docker compose exec sharex-manager codex login --device-auth`.
- Le build échoue si les `NEXT_PUBLIC_*` requis manquent ou si une URL `localhost` se retrouve figée dans le bundle client.

> 💾 Sauvegardez `uploads/`, `data/`, `config/` et `module-data/`. Traitez `codex-home/` comme un secret : il ne doit apparaître ni dans une sauvegarde publique, ni dans une image, ni dans les logs.

## Sécurité du déploiement

- **Frontière réseau** : l’application n’écoute que sur `127.0.0.1` ; le reverse proxy écrase `X-Real-IP`, seul en-tête utilisé par l’application pour l’adresse cliente (quotas, journaux, better-auth).
- **Secrets** : `.env`, `data/`, `config/uploads.json`, `module-data/`, `codex-home/` et les sauvegardes n’entrent jamais dans Git ni dans le contexte Docker. Sur l’hôte, répertoires en `0700` et fichiers en `0600`.
- **Après déploiement** : vérifier que seul `127.0.0.1:<port>` est publié, que les domaines de l’application et des images répondent, qu’un accès direct à l’IP d’origine est fermé, et que les en-têtes HSTS, CSP, `X-Content-Type-Options`, `X-Frame-Options` et `Permissions-Policy` sont présents.
- **Petit serveur** : ne construisez pas l’image sur un VPS aux ressources limitées (un build Next.js peut le saturer). Construisez et testez ailleurs, chargez l’image terminée sur le serveur (`docker save | zstd | ssh … docker load`), puis lancez `docker compose up -d --no-build sharex-manager`. Gardez un tag de rollback avant de remplacer l’image active.

Référence : [`docs/security.md`](https://github.com/pedrokarim/sharex-manager/blob/main/docs/security.md).

## Mise à jour automatique par cron (pull-based)

`bun run deploy:cron` (`cli/commands/deploy-cron.ts`) compare la branche locale au remote et redéploie **seulement s’il y a du nouveau**. Il **construit l’image sur le serveur** : à réserver à une machine qui en a les moyens (voir plus haut).

### Test manuel (depuis la racine du dépôt)

```bash
bun run deploy:cron
```

### Exemple de cron (toutes les 2 h)

```bash
0 */2 * * * cd /chemin/vers/sharex-manager && bun run deploy:cron >> /var/log/sharex-manager-deploy.log 2>&1
```

Le `cd` est indispensable : le script doit tourner à la racine du projet.

### Fonctionnement

Pose un **verrou** (avec détection de verrou périmé), puis `git fetch --prune`, et compare `HEAD` à `<remote>/<branche>`. S’ils sont identiques : rien à faire. Sinon : `git checkout -f`, `git reset --hard`, `git clean -fd` (option), `docker compose stop` (option), `docker compose build` (option), puis `docker compose up -d --remove-orphans`.

### Variables de réglage (défauts)

| Variable | Défaut |
| --- | --- |
| `DEPLOY_BRANCH` | `main` |
| `DEPLOY_REMOTE` | `origin` |
| `DEPLOY_LOCK_FILE` | `.deploy.lock` |
| `DEPLOY_LOCK_STALE_MINUTES` | `60` |
| `DEPLOY_GIT_CLEAN` | `true` |
| `DEPLOY_DOCKER_COMPOSE_COMMAND` | `docker compose` |
| `DEPLOY_DOCKER_COMPOSE_FILE` | `docker-compose.yml` |
| `DEPLOY_DOCKER_STOP` | `true` |
| `DEPLOY_DOCKER_BUILD` | `true` |
| `DEPLOY_DOCKER_BUILD_NO_CACHE` | `false` |

Options équivalentes : `--branch`, `--remote`, `--lock-file`, `--lock-stale-minutes`, `--compose-command`, `--compose-file`, `--no-clean`, `--no-stop`, `--no-build`, `--build-no-cache`.

> 🔐 Lancez le cron sans les droits root, protégez la branche déployée (tout ce qui y arrive part en production) et sauvegardez les volumes. Attention : `git clean -fd` supprime les fichiers non suivis et non ignorés.

➡️ Avant une exposition publique, lisez la section « Sécurité » de la **[FAQ](FAQ)**.
