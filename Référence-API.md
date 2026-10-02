# Référence API

Toutes les routes vivent sous `src/app/api/`. Les messages d’erreur du serveur sont en français (reproduits tels quels ci-dessous).

## Contrôle d’accès

Il n’y a pas de `middleware.ts` : Next.js 16 utilise `src/proxy.ts`, qui ajoute des en-têtes mais **laisse passer toutes les requêtes, par conception** (il voit aussi le domaine d’images et les fichiers statiques). **Chaque route se protège donc elle-même**, soit par le garde commun `requireAccess("user" | "admin")` de `src/lib/api-guard.ts`, soit par un contrôle de session écrit dans la route. Le test `tests/security/routes.test.ts` échoue dès qu’une route n’a aucun contrôle d’accès sans figurer dans la liste des routes publiques.

| Modèle | Vérification | Utilisé par |
| --- | --- | --- |
| **Session** | session better-auth (`auth.api.getSession` ou `requireAccess("user")`) | la plupart des routes de gestion |
| **Admin** | rôle `admin` (`requireAccess("admin")` ou test du rôle) | gestion des modules, `/api/admin/*`, écritures de `/api/settings/*` |
| **Clé API (en-tête)** | `x-api-key` → `data/api-keys.json` | **`/api/upload`** |
| **Clé API (formulaire) ou session** | champ `apiKey` | `/api/colors` |
| **Jeton de suppression** | `?token=` | `DELETE /api/files/<fichier>` |
| **Public sauf fichier privé** | `isFileSecure()` | `/img-handler/<fichier>`, `/api/thumbnails/<fichier>` |
| **Public** | aucune | `/api/auth/*`, `/api/public/*`, `/api/contact` |

`requireAccess` refuse aussi une requête dont l’en-tête `Origin` n’appartient pas aux origines de confiance (voir **[Configuration](Configuration)**) : `401 Non autorisé`, `403 Réservé aux administrateurs` ou `403 Origine refusée`.

---

## `POST /api/upload`

Envoi principal (ShareX, `fu`, application Android). **Auth : en-tête `x-api-key`.** Cette route est exclue du proxy, qui tronquerait les corps de plus de 10 Mo.

**Requête** : `multipart/form-data`, champ fichier **`file`**, en-tête `Content-Length` obligatoire.

**Pipeline** : clé présente → clé connue et non expirée → `Content-Length` annoncé et compatible avec `maxFileSize` (**avant** toute lecture du corps) → fichier présent → permission de la clé selon l’extension (mise à jour de `lastUsed`) → types autorisés par la configuration → tailles minimale et maximale → écriture (les images passent par les modules de traitement activés) → miniature (Sharp) → jeton de suppression → historique → diffusion temps réel aux galeries ouvertes.

Le fichier est **public** dès l’envoi : l’URL renvoyée est faite pour être partagée.

**Succès `200`**

```json
{
  "url": "<url du fichier>",
  "thumbnail_url": "<url miniature | null>",
  "deletion_url": "<url>?token=<token>",
  "key": { "name": "<nom de la clé>", "lastUsed": "<ISO>" }
}
```

**Erreurs**

| Code | `error` | Déclencheur |
| --- | --- | --- |
| 401 | `Clé API manquante` | en-tête `x-api-key` absent |
| 403 | `Clé API invalide ou permissions insuffisantes` | clé inconnue ou expirée, ou sans la permission du type de fichier |
| 411 | `Taille de l'envoi non annoncée` | `Content-Length` absent ou nul |
| 413 | `La taille du fichier dépasse la limite de {n}MB` | `Content-Length` supérieur à la limite (plus 1 Mo de marge) |
| 400 | `Aucun fichier fourni` | champ `file` absent |
| 400 | `L'upload d'images n'est pas autorisé` | images désactivées dans la configuration |
| 400 | `L'upload de documents n'est pas autorisé` | documents désactivés |
| 400 | `L'upload d'archives n'est pas autorisé` | archives désactivées |
| 400 | `Type de fichier non supporté` | extension hors images, documents et archives |
| 400 | `La taille du fichier est inférieure à la limite minimale de {n}KB` | trop petit |
| 400 | `La taille du fichier dépasse la limite de {n}MB` | trop grand |
| 400 | `Un fichier avec ce nom existe déjà` | nom déjà pris et `replaceExisting` à `false` |
| 500 | `Une erreur est survenue lors de l'upload` | exception |

---

## Fichiers servis

| Route | Accès | Notes |
| --- | --- | --- |
| `/img-handler/<fichier>` | public | sert le fichier ; s’il est **privé** et que le visiteur n’est pas connecté, renvoie l’image `unauthorized.png`. Le domaine d’images y est réécrit (`next.config.mjs`). |
| `GET /api/thumbnails/<fichier>` | public sauf fichier privé | miniature JPEG de 300 px au plus (1200 px avec `?size=large`) ; fichier privé sans session : `404`. `Cache-Control` public d’un an, `private, no-store` pour un fichier privé. |
| `GET /api/files/<fichier>` | public | sert le fichier |
| `DELETE /api/files/<fichier>` | session **ou** `?token=` | `204` ; jeton invalide : `403` |

---

## Clés API

| Route | Méthode | Auth | Description |
| --- | --- | --- | --- |
| `/api/api-keys` | `GET` | session | liste les clés (objets complets) |
| `/api/api-keys` | `POST` | session | crée une clé `{ name, permissions, expiresAt? }` et la renvoie |
| `/api/api-keys/<id>` | `DELETE` | session | supprime une clé (`204`, ou `404 Clé non trouvée`) |

Modèle stocké (`data/api-keys.json`) : `{ id: "key_…", name, key: "sk_…", createdAt, expiresAt | null, createdBy, permissions, lastUsed? }`.

---

## Fichiers et albums (session)

| Route | Méthodes | Notes |
| --- | --- | --- |
| `/api/files` | GET | liste paginée : `page`, `q`, `secure`, `starred`, `sort` (`name`, `date`, `size`), `order`, `start`, `end`, `limit` (12 par défaut, 60 au plus) |
| `/api/files` | POST, DELETE | envoi depuis l’interface ; suppression (`?id=`) |
| `/api/files?filename=<fichier>` | PUT | rend le fichier privé ou public (champ `isSecure`, liste `data/secure-files.json`) |
| `/api/files/<fichier>/metadata` | GET | métadonnées |
| `/api/files/<fichier>/star` | PUT | bascule favori |
| `/api/files/<fichier>/albums` | GET | albums contenant le fichier |
| `/api/files/batch` | POST | actions de masse : `add_to_album`, `remove_from_albums` |
| `/api/files/albums/batch` | POST | albums de plusieurs fichiers (100 au plus par requête) |
| `/api/albums` | GET, POST | liste, création ; `visibility` (`private`, `link` ou `catalog`) est facultatif à la création, `private` par défaut |
| `/api/albums/<id>` | GET, PUT, DELETE | contrôle du propriétaire (`403 Accès interdit`) ; `PUT` accepte `visibility` : `private`, `link` (public par lien, génère un `publicSlug`) ou `catalog` (public et présenté au catalogue). L’ancien champ `isPublic: true`, envoyé seul, vaut `catalog` |
| `/api/albums/<id>/files` | GET, POST, DELETE | fichiers de l’album |
| `/api/albums/stats` | GET | statistiques des albums |

---

## Galerie, statistiques, historique, couleurs

| Route | Méthode | Auth | Réponse |
| --- | --- | --- | --- |
| `/api/gallery/upload` | POST | session | envoi web (méthode `web` dans l’historique) |
| `/api/gallery/process` | POST | session | repasse une image existante dans les modules de traitement activés |
| `/api/gallery/stream` | GET | session | flux SSE des nouveaux fichiers |
| `/api/stats` | GET | session | totaux, par extension, distribution, croissance, `uploadsByMethod` |
| `/api/stats/geo` | GET | session | `{ topIps, geoMarkers }` |
| `/api/stats/stream` | GET | session | flux SSE des statistiques |
| `/api/history` | GET | session | historique paginé et filtrable (`page`, `pageSize`, `sortField`, `sortOrder`, `startDate`, `endDate`, `userId`, `uploadMethod`, `q`) |
| `/api/history/<id>` | DELETE | session | supprime une entrée |
| `/api/colors` | POST | session **ou** clé (`apiKey`) | `{ colors: { dominant, palette[], isDark } }` |

---

## Catalogue public

| Route | Méthode | Description |
| --- | --- | --- |
| `/api/public/catalog` | GET | albums présentés au catalogue, avec images en option (`limit`, `includeImages`, `images`, `imagesLimit`, `imagesOffset`…) |
| `/api/public/albums/<slug>` | GET | un album public (par lien ou au catalogue) et ses fichiers |

---

## Modules

| Route | Auth | Rôle |
| --- | --- | --- |
| `GET /api/modules`, `/by-type`, `/nav-items`, `/file-actions` | session | listes pour l’interface |
| `POST /api/modules/ui`, `/apply` | session | interface et application d’un module à un fichier |
| `POST /api/modules/call-function` | session + liste `functions` | appel d’une fonction serveur d’un module (voir ci-dessous) |
| `GET /api/modules/<nom>/settings` | session | réglages |
| `GET /api/modules/<nom>/data/<chemin>` | session | fichiers de données du module |
| `POST /api/modules/<nom>/upload` | session | dépôt d’un média dans le module (voir ci-dessous) |
| `PUT /api/modules/<nom>/settings` | **admin** | modification des réglages |
| `POST /api/modules/enable`, `/disable`, `/<nom>/toggle` | **admin** | activation |
| `POST /api/modules/install` | **admin** | installation depuis une archive `.zip` |
| `POST /api/modules/install-dependencies`, `/install-all-dependencies` | **admin** | dépendances npm des modules |
| `DELETE /api/modules/<nom>/delete` | **admin** | suppression |

**`call-function`** : corps JSON `{ moduleName, functionName, args }` (`Content-Type: application/json` exigé, sinon `415`). La fonction doit être exportée par le module ; `initModule` et `processImage` ne peuvent jamais être appelées de l’extérieur. Un compte `user` ne peut appeler que les fonctions déclarées `"user"` dans la table `functions` du `module.json` ; tout le reste est réservé aux administrateurs (`403`).

**`/api/modules/<nom>/upload`** : `multipart/form-data`, champ `file`, `Content-Length` obligatoire (`411` sinon). Le module doit être activé et déclarer `uploads` dans son `module.json` ; la taille maximale est `uploads.maxMb` (50 Mo par défaut, 95 Mo pour Clip Studio), les types acceptés `uploads.kinds` (`image`, `video`, `audio`, reconnus par leur signature). Le fichier est écrit en flux dans `modules/<nom>/data/assets/`. Comme `/api/upload`, cette route est exclue du proxy.

---

## Administration et réglages

| Route | Auth |
| --- | --- |
| `/api/admin/users` (GET, POST, PUT, DELETE) | admin ; les hash ne sont jamais renvoyés par `GET` |
| `/api/admin/logs` (GET, DELETE) | admin |
| `/api/admin/theme` (GET, PUT) | admin ; thème global du site (mode et couleurs) |
| `/api/settings/config` | GET : configuration réelle avec session, valeurs par défaut sinon ; PUT : admin |
| `/api/settings/domains` | GET : session ; POST, PUT, DELETE : admin |
| `/api/settings/domains/config` | GET : session ; PUT : voir **[FAQ](FAQ)** |
| `/api/uploads/config` (GET, POST) | session |
| `/api/contact` (POST) | public, limité en débit |

---

> 🔒 Le modèle de sécurité (captures publiques par défaut, fichiers privés, droits des comptes) est résumé dans la section « Sécurité » de la **[FAQ](FAQ)**.
