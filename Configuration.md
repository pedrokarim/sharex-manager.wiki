# Configuration

Deux niveaux : les **variables d’environnement** (`.env`, créé par `bun run setup`) et la **configuration d’upload** (`config/uploads.json`, modifiable aussi depuis **Uploads → Configuration**).

## Authentification

Deux modes exclusifs, choisis par `SHAREX_AUTH_PROVIDER`. Sans valeur, le mode intégré s’applique. L’authentification repose sur **better-auth** ; sa base est `data/auth.db` (SQLite), créée ou migrée au démarrage du serveur.

| Mode | Valeur | Usage |
| --- | --- | --- |
| Intégré | `builtin` (défaut) | Comptes locaux, identifiant et mot de passe (hash bcrypt) |
| Ascencia ID | `ascencia` | SSO OIDC, politique d’accès centralisée |

**Mode intégré** : l’inscription libre est désactivée. Le premier administrateur vient de `bun run setup` (voir **[Installation](Installation)**). La page **Administration → Utilisateurs** (`/admin/users`) crée, modifie et supprime les comptes, directement dans la base d’authentification. Deux rôles : `admin` et `user`. Pour changer le mot de passe d’un compte existant : `bun scripts/auth-set-password.ts <username>`.

**Ascencia ID** : créez dans la console Ascencia ID une application de type `web` avec :

- URI de retour : `https://<votre-domaine>/api/auth/oauth2/callback/ascencia` ;
- flux `authorization_code` avec PKCE S256 ;
- scopes `openid`, `profile`, `email`, `offline_access` et `ascencia.roles` ;
- politique `role_gated` avec au moins un rôle requis.

La politique d’accès est appliquée par Ascencia ID avant l’émission des jetons. `ASCENCIA_ADMIN_ROLES` décide ensuite qui devient `admin` dans ShareX Manager (défaut : `superadmin`, plusieurs rôles séparés par des virgules) ; les autres personnes admises sont de simples utilisateurs. Aucun compte existant n’est rattaché automatiquement par son e-mail.

Revenir à `SHAREX_AUTH_PROVIDER=builtin` puis redémarrer suffit à repasser en mode intégré : la base locale est conservée dans les deux modes. Les endpoints mot de passe sont désactivés tant que le mode Ascencia ID est actif.

> 🔐 Ne placez jamais `ASCENCIA_CLIENT_SECRET` dans Git, dans un argument de build Docker ou dans une variable `NEXT_PUBLIC_*`.

## Variables d’environnement

| Variable | Rôle | Défaut / exemple |
| --- | --- | --- |
| `SHAREX_AUTH_PROVIDER` | Mode d’authentification | `builtin` |
| `AUTH_SECRET` | **Requis** : secret des sessions (généré par `bun run setup`) | – |
| `AUTH_URL` | URL de base de l’application pour better-auth | `https://sharex.example.com` |
| `ASCENCIA_ISSUER` | Émetteur OIDC (mode `ascencia`) | `https://id.ascencia.re` |
| `ASCENCIA_CLIENT_ID` / `ASCENCIA_CLIENT_SECRET` | Identifiants de l’application (mode `ascencia`, obligatoires) | – |
| `ASCENCIA_ADMIN_ROLES` | Rôles traduits en `admin` | `superadmin` |
| `PORT` | Port du serveur | `3000` |
| `UPLOAD_PATH` | Dossier où les fichiers envoyés sont écrits | `./uploads` |
| `NEXT_PUBLIC_API_URL` | URL publique de l’application, utilisée côté client (fichier `.sxcu`, QR code) | – |
| `NEXT_PUBLIC_SITE_URL` | URL publique pour les métadonnées et images Open Graph | – |
| `NEXT_PUBLIC_APP_DOMAIN` | Domaine public de l’application | – |
| `NEXT_PUBLIC_IMAGE_DOMAIN` | Domaine de service des images | – |
| `OPENAI_API_KEY`, `STABILITY_API_KEY`, `GOOGLE_API_KEY` | Clés des moteurs API d’AI Image Gen ; elles priment sur celles saisies dans le module | – |
| `AI_IMAGE_GEN_ALLOW_UNSANDBOXED` | `1` autorise le réglage « sans bac à sable » de Codex (voir **[Modules](Modules)**) | non défini |
| `CODEX_HOME` | Dossier de session de Codex CLI (défini à `/app/codex-home` dans l’image Docker) | – |
| `SMTP_HOST`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM`, `MAIL_FROM_NAME`, `CONTACT_EMAIL` | Envoi d’e-mails (formulaire de contact de la page vitrine) | – |
| `THEME_DB_PATH` | Chemin de la base SQLite du thème global | `data/themes.db` |
| `YOUTUBE_CLIENT_ID`, `YOUTUBE_CLIENT_SECRET` | Application OAuth Google des comptes YouTube (voir **[Comptes connectés](Comptes-connectés)**) ; sinon saisie dans la page | – |
| `FACEBOOK_CLIENT_ID`, `FACEBOOK_CLIENT_SECRET`, `FACEBOOK_CONFIG_ID`, `FACEBOOK_EXTENDED_CONFIG_ID` | Application Meta des pages Facebook et ses configurations Facebook Login for Business | – |
| `INSTAGRAM_CLIENT_ID`, `INSTAGRAM_CLIENT_SECRET` | Instagram app ID et secret (« Instagram API with Instagram Login ») | – |
| `THREADS_CLIENT_ID`, `THREADS_CLIENT_SECRET` | Threads App ID et secret de l’application dédiée | – |
| `CONNECTIONS_ENCRYPTION_KEY` | Clé de chiffrement des jetons des comptes connectés (32 octets en base64) ; sans elle, dérivée d’`AUTH_SECRET` | – |

`AUTH_URL`, `NEXT_PUBLIC_API_URL` et `https://<NEXT_PUBLIC_APP_DOMAIN>` forment la liste des origines de confiance (en développement, `http://localhost:<PORT>` s’y ajoute). better-auth et le garde commun des routes d’API refusent une requête dont l’en-tête `Origin` n’y figure pas.

> ⚠️ Les variables `NEXT_PUBLIC_*` sont **figées dans le bundle client au moment du build**. Après les avoir changées, reconstruisez (`bun run build`, ou l’image Docker, qui les reçoit en `--build-arg`).

## Configuration d’upload (`config/uploads.json`)

Lue à chaque envoi (repli sur des valeurs par défaut si le fichier est illisible). Schéma (`src/lib/types/upload-config.ts`) :

```jsonc
{
  "allowedTypes": { "images": true, "documents": true, "archives": true },

  "limits": {
    "maxFileSize": 10,          // en Mo
    "minFileSize": 1,           // en Ko
    "maxFilesPerUpload": 50,
    "maxFilesPerType": { "images": 30, "documents": 20, "archives": 10 }
  },

  "filenamePattern": "{random}", // ex. "{timestamp}-{random}-{original}"

  "thumbnails": {
    "enabled": true,
    "maxWidth": 200, "maxHeight": 200,
    "quality": 80,
    "format": "auto",            // auto | jpeg | png | webp
    "preserveFormat": true,
    "fit": "cover",              // cover | contain | fill | inside | outside
    "background": "rgba(255,255,255,0)",
    "progressive": true, "blur": 0, "sharpen": false, "metadata": true
  },

  "storage": {
    "path": "./uploads",
    "structure": "flat",
    "preserveFilenames": false,
    "replaceExisting": false,
    "thumbnailsPath": "thumbnails",
    "dateFormat": { "folderStructure": "YYYY/MM", "timezone": "Europe/Paris" },
    "permissions": { "files": "0644", "directories": "0755" }
  },

  "domains": {
    "list": [
      { "id": "default", "name": "Default", "url": "https://img.example.com", "isDefault": true }
    ],
    "defaultDomain": "default",
    "useSSL": true,
    "pathPrefix": "/"
  }
}
```

### Détails importants

- **Unités** : `maxFileSize` est en **Mo**, `minFileSize` en **Ko**.
- **Types et extensions** : les booléens de `allowedTypes` activent ou désactivent chaque famille ; les extensions sont fixées dans le code :
  - **Images** : `jpg`, `jpeg`, `png`, `gif`, `webp`
  - **Documents** : `pdf`, `doc`, `docx`, `txt`
  - **Archives** : `zip`, `rar`
- **Nom des fichiers** : `filenamePattern` accepte `{timestamp}`, `{random}` et `{original}` ; `preserveFilenames: true` garde le nom d’origine (assaini). Si `replaceExisting` vaut `false`, un nom déjà pris est refusé.
- **Emplacement** : les fichiers sont écrits dans le dossier `UPLOAD_PATH` (défaut `./uploads`) ; les miniatures dans son sous-dossier `thumbnailsPath`, sous le nom `thumb_<fichier>`.
- **Miniatures** : générées par **Sharp** pour les images seulement, si `thumbnails.enabled` vaut `true`.
- **URL renvoyée** : domaine par défaut + `pathPrefix` + nom du fichier ; `useSSL: true` force `https:`. Les domaines se gèrent aussi dans **Paramètres → Domaines** (`/settings/domains`).
- **Domaine d’images** : la réécriture qui sert les fichiers d’un domaine d’images via `/img-handler` est déclarée dans `next.config.mjs` pour l’hôte `img.ascencia.re`. Pour votre propre domaine d’images, adaptez cette règle.

> 💡 La page **Uploads → Configuration** (`/uploads/config`) édite ce fichier sans le toucher à la main ; l’enregistrement est réservé aux administrateurs.

![Configuration des uploads](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/configuration-uploads.webp)

➡️ Suite : **[Fonctionnalités](Fonctionnalités)** ou **[Clés API](Clés-API)**.
