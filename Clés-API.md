# Clés API

Les clés API authentifient les envois venant de ShareX, de `fu` (Flameshot) ou de l’application Android. Chaque clé porte ses propres **permissions**.

## Créer une clé

1. **Paramètres → Clés API** (`/settings/api-keys`).
2. Cliquez sur **Nouvelle clé**.
3. Donnez un **nom**, cochez les **permissions** et, si besoin, une **date d’expiration**.

![Gestion des clés API](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/cles-api.webp)

## Permissions

| Permission | Autorise l’envoi de | Extensions |
| --- | --- | --- |
| `uploadImages` | Images | jpg, jpeg, png, gif, webp |
| `uploadText` | Documents | pdf, doc, docx, txt |
| `uploadFiles` | Autres fichiers | tout ce qui n’est ni image, ni document, ni archive |
| `extractColors` | Extraction de couleurs (optionnelle) | – |

Les archives (`zip`, `rar`) demandent la permission « fichiers » de la clé, en plus d’être autorisées dans la configuration d’upload (`allowedTypes.archives`). La permission `extractColors` est prévue mais pas encore proposée dans l’interface : aujourd’hui, toute clé valide peut appeler `/api/colors`.

## Modèle de clé

- **Format** : `sk_` suivi de 32 caractères.
- **Stockage** : `data/api-keys.json`.
- **Expiration** : `expiresAt` vaut `null` (jamais) ou une date ISO ; une clé expirée est refusée avant même la lecture du fichier envoyé.
- **`lastUsed`** : mis à jour à chaque envoi accepté.

## Utiliser la clé

L’envoi se fait en `POST multipart/form-data` sur **`/api/upload`**, champ fichier **`file`**, avec l’en-tête **`x-api-key: sk_…`** et un `Content-Length`. La réponse contient l’URL publique du fichier :

```json
{ "url": "https://…", "thumbnail_url": "https://…|null",
  "deletion_url": "https://…?token=…", "key": { "name": "…", "lastUsed": "…" } }
```

Détails et codes d’erreur : **[Référence API](Référence-API)**.

## Configuration ShareX (`.sxcu`)

Dans le détail d’une clé, l’onglet **« Configuration ShareX »** génère un fichier `.sxcu` prêt à l’emploi (en-tête `x-api-key`, envoi `multipart`, `URL: {json:url}`, destinations déduites des permissions). Cliquez sur **Copier**.

![Configuration ShareX d’une clé](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/configuration-sharex.webp)

Ce fichier fonctionne avec :

- **Windows** : ShareX, voir le **[guide](Configuration-Windows)** ;
- **Linux** : `fu` et Flameshot, voir le **[guide](Configuration-Linux)**.

## QR code mobile

L’onglet **« QR Code Mobile »** encode l’URL du serveur, la clé et ses permissions pour configurer l’**[application Android](Application-mobile)** d’un simple scan.

> 🔒 Une clé donne un droit d’envoi sur votre serveur : ne la partagez pas, limitez ses permissions et fixez une expiration quand c’est possible. Un compte non administrateur ne voit et ne supprime que ses propres clés.
