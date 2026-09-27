# Fonctionnalités

Tour d’horizon de l’interface. L’espace applicatif demande une connexion ; les **fichiers partagés**, le **catalogue public** et les pages vitrines restent accessibles à tous.

## Galerie

La **Galerie** (`/gallery`) affiche vos fichiers en mosaïque ou en liste, regroupés par mois, avec recherche, filtres et tri. Chaque fichier propose ses actions : favori, privé, suppression, métadonnées, ajout à un album, et les actions des modules activés (menu contextuel). Un envoi par glisser-déposer depuis le navigateur est possible, et les nouveaux fichiers apparaissent en temps réel.

![Galerie](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/galerie.webp)

La **visionneuse** plein écran permet de parcourir les fichiers et d’y appliquer les modules.

![Visionneuse](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/visionneuse.webp)

Sous-menus de la galerie :

- **Récents** : derniers envois ;
- **Favoris** (`/gallery/starred`) : fichiers marqués d’une étoile ;
- **Sécurisés** (`/gallery/secure`) : fichiers rendus privés.

L’interface existe en thème clair et sombre, et s’adapte au mobile.

| Thème clair | Sur mobile |
| --- | --- |
| ![Galerie en thème clair](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/galerie-clair.webp) | ![Galerie sur mobile](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/galerie-mobile.webp) |

## Liens publics et fichiers privés

Le but du produit est de **partager un lien** : un fichier envoyé par ShareX, `fu` ou l’application Android est **public par défaut**, et son URL fonctionne immédiatement pour n’importe qui.

Un fichier ne devient privé que si vous le marquez ainsi dans l’interface. La liste des fichiers privés est conservée dans `data/secure-files.json`. Pour un visiteur non connecté, une image privée est remplacée par une image « accès non autorisé », et sa miniature n’est servie qu’avec une session.

## Albums et catalogue public

Organisez vos images en **albums** (`/albums`). Un album rendu **public** reçoit un identifiant d’URL (`slug`) et apparaît dans le **catalogue** ; seul ce que vous publiez y est visible.

| Page publique | URL |
| --- | --- |
| Catalogue | `/catalog` |
| Albums publics | `/catalog/albums` |
| Album public | `/catalog/albums/<slug>` |
| Galerie publique (images des albums publics) | `/catalog/gallery` |

| Albums | Catalogue public |
| --- | --- |
| ![Albums](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/albums.webp) | ![Catalogue public](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/catalogue-public.webp) |

## Uploads : historique, statistiques, configuration

- **Historique** (`/uploads/history`) : tous les envois, filtrables par date, méthode (`api`, `web`, `sharex`), utilisateur et recherche.
- **Stats** (`/uploads/stats`) : volume total, répartition par extension, distribution des tailles, croissance mensuelle, envois par méthode, et **géolocalisation** des adresses IP sur une carte.
- **Configuration** (`/uploads/config`) : types autorisés, limites, miniatures, stockage (voir **[Configuration](Configuration)**).

| Historique | Statistiques |
| --- | --- |
| ![Historique](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/historique.webp) | ![Statistiques](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/statistiques.webp) |

## Clés API et intégrations

**Paramètres → Clés API** (`/settings/api-keys`) : créez des clés avec permissions par type de fichier, récupérez la **configuration ShareX `.sxcu`** et un **QR code** pour l’application Android. Voir **[Clés API](Clés-API)**.

## Paramètres

- **Préférences** (`/settings/preferences`)
- **Éditeur de thème** (`/settings/theme`)
- **Domaines** (`/settings/domains`) : URL de base des fichiers
- **Modules** (`/modules`) : liste des modules ; leur gestion est réservée aux administrateurs (voir **[Modules](Modules)**)
- **Compte** (`/account`)

## Modules

Les modules activés ajoutent leurs entrées au menu latéral (par exemple **AI Image Gen** et **Clip Studio**) et leurs actions au menu contextuel de la galerie. Voir **[Modules](Modules)**.

## Outils

**Outils** (`/tools`) est une passerelle vers deux services annexes : **Just Tools** (<https://just-tools.ascencia.re>) et **MCInfo** (<https://mcinfo.ascencia.re>).

## Administration (rôle admin)

Le menu **Administration** n’apparaît que pour les administrateurs :

- **Utilisateurs** (`/admin/users`) : comptes et rôles ;
- **Logs** (`/admin/logs`) : journal d’activité ;
- **Thème global** (`/admin/theme`), **Configuration système** (`/admin/system`), **Sécurité** (`/admin/security`).

## Connexion

Connexion par identifiant et mot de passe (mode intégré) ou via Ascencia ID, selon la configuration. Deux rôles : **admin** et **user**. Voir **[Configuration](Configuration)**.

![Page de connexion](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/connexion.webp)

➡️ Pour brancher un client d’envoi : **[Clés API](Clés-API)**, puis **[Windows](Configuration-Windows)**, **[Linux](Configuration-Linux)** ou **[Android](Application-mobile)**.
