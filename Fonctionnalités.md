# Fonctionnalités

Tour d'horizon de l'interface. Les pages applicatives sont protégées (connexion requise) ; le **catalogue** et les pages marketing sont publics.

## Galerie d'images

La page principale (**Galerie**) liste tous vos fichiers avec miniatures, recherche, tri, et actions par fichier (favori ⭐, sécurisé 🔒, suppression, métadonnées, ajout à un album).

![Galerie d'images](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/website/img/app-gallery.jpg)

Vues dédiées :
- **Galerie → Récents** : derniers uploads
- **Galerie → Favoris** (`/gallery/starred`) : fichiers marqués ⭐
- **Images sécurisées** (`/gallery/secure`) : fichiers déplacés dans un espace protégé

## Albums & catalogue public

Organisez vos images en **albums** (`/albums`). Un album peut être rendu **public** : il apparaît alors dans le **catalogue** accessible à tous via un `slug`.

| Page publique | URL |
| --- | --- |
| Catalogue d'albums | `/catalog` |
| Galerie publique | `/catalog/gallery` |
| Album public | `/catalog/albums/<slug>` |

![Catalogue public](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/website/img/catalog.png)

![Galerie publique](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/website/img/catalog-gallery.jpg)

## Uploads, historique & statistiques

- **Uploads** (`/uploads`) : envoi par glisser-déposer depuis le web
- **Historique** (`/uploads/history`) : tous les uploads, filtrables par méthode (`api` / `web` / `sharex`), date, utilisateur
- **Statistiques** (`/uploads/stats`) : volume total, répartition par type, distribution des tailles, croissance mensuelle, et **géolocalisation** des IP (carte)

## Clés API & intégrations

**Paramètres → Clés API** (`/settings/api-keys`) : créez des clés avec permissions (images / texte / fichiers), récupérez la **config ShareX `.sxcu`** et un **QR code** pour l'app mobile. Voir **[Clés API](Clés-API)**.

![Gestion des clés API](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/website/img/app-api-keys.png)

## Paramètres

- **Domaines** (`/settings/domains`) : URLs de base des fichiers
- **Préférences** (`/settings/preferences`)
- **Thème** (`/settings/theme`) : clair/sombre + personnalisation des couleurs

## Modules

**Modules** (`/modules`) : activez/désactivez/configurez des plugins de traitement d'image (crop, resize, watermark, génération IA…). Voir **[Modules](Modules)**.

## Administration (rôle admin)

- **Utilisateurs** (`/admin/users`) — création/gestion des comptes et rôles
- **Logs** (`/admin/logs`) — journal d'activité
- **Sécurité / Système / Thème global** — réglages avancés

## Authentification

Connexion par identifiant/mot de passe (NextAuth v5, sessions JWT). Deux rôles : **admin** et **user**.

![Page de connexion](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/website/img/login.png)

➡️ Pour brancher un client d'upload : **[Clés API](Clés-API)** → **[Windows](Configuration-Windows)** / **[Linux](Configuration-Linux)** / **[Mobile](Application-mobile)**.
