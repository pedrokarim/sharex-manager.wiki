# Fonctionnalités

Tour d’horizon de l’interface. L’espace applicatif demande une connexion ; les **fichiers partagés**, le **catalogue public** et les pages vitrines restent accessibles à tous.

## Galerie

La **Galerie** (`/gallery`) affiche vos fichiers en grille, en liste ou en détails, regroupés par mois, avec recherche et tri. Chaque fichier propose ses actions : favori, privé, suppression, téléchargement (l’original ou une version sans métadonnées), ajout à un album, et les actions des modules activés (menu contextuel). Les nouveaux fichiers apparaissent en temps réel.

Une **frise chronologique** remplace la barre de défilement : elle apparaît quand on défile ou qu’on approche du bord droit, et un clic y amène la galerie à un mois donné, même s’il n’est pas encore chargé. Les séparateurs de mois ouvrent « Aller à une date ».

Le bouton **Ajouter** réunit toutes les provenances : fichiers de l’ordinateur, image d’un autre site par son lien (téléchargée par le serveur), et contenus des modules activés (rendus d’AI Image Gen, clips de Clip Studio).

Une pastille signale les images signées ou déclarées générées par IA ; la visionneuse détaille ce que le fichier porte (manifeste C2PA, EXIF, XMP).

![Galerie](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/galerie.webp)

La **visionneuse** permet de parcourir les fichiers et d’y appliquer les modules. Elle s’ouvre en plein écran ou dans une fenêtre posée sur la page : le choix se fait une fois, dans **Préférences → Galerie → Ouverture d’un fichier**.

![Visionneuse](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/visionneuse.webp)

Sous-menus de la galerie :

- **Récents** : derniers envois ;
- **Favoris** (`/gallery/starred`) : fichiers marqués d’une étoile ;
- **Sécurisés** (`/gallery/secure`) : fichiers rendus privés.

L’interface existe en clair et en sombre, et s’adapte au mobile. Pendant un chargement, la page montre des gabarits à la place du contenu, jamais un écran vide.

| Thème clair | Sur mobile |
| --- | --- |
| ![Galerie en thème clair](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/galerie-clair.webp) | ![Galerie sur mobile](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/galerie-mobile.webp) |

## Liens publics et fichiers privés

Le but du produit est de **partager un lien** : un fichier envoyé par ShareX, `fu` ou l’application Android est **public par défaut**, et son URL fonctionne immédiatement pour n’importe qui.

Un fichier ne devient privé que si vous le marquez ainsi dans l’interface. La liste des fichiers privés est conservée dans `data/secure-files.json`. Pour un visiteur non connecté, une image privée est remplacée par une image « accès non autorisé », et sa miniature n’est servie qu’avec une session.

## Albums et catalogue public

Organisez vos images en **albums** (`/albums`). Un album a l’une de ces trois visibilités :

| Visibilité | Effet |
| --- | --- |
| **Privé** (par défaut) | visible de vous seul |
| **Public par lien** | accessible à qui connaît son adresse (`/catalog/albums/<slug>`), absent du catalogue |
| **Public au catalogue** | accessible par son adresse et présenté dans le **catalogue** |

La visibilité se règle à la création de l’album, dans sa fenêtre de modification, depuis le menu de sa carte (ou son menu contextuel) et sur sa page. Une petite icône la rappelle partout où l’album est cité, par exemple quand on y range un fichier depuis la galerie. Seul ce que vous publiez au catalogue y est visible.

| Page publique | URL |
| --- | --- |
| Catalogue | `/catalog` |
| Albums du catalogue | `/catalog/albums` |
| Album public (par lien ou au catalogue) | `/catalog/albums/<slug>` |
| Galerie publique (images des albums du catalogue) | `/catalog/gallery` |

| Albums | Catalogue public |
| --- | --- |
| ![Albums](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/albums.webp) | ![Catalogue public](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/catalogue-public.webp) |

## Uploads : historique, statistiques, configuration

- **Historique** (`/uploads/history`) : tous les envois, avec une barre de filtres condensée (recherche, méthode `api`, `web` ou `sharex`, période).
- **Stats** (`/uploads/stats`) : volume total, répartition par extension, distribution des tailles, croissance mensuelle, envois par méthode, et **géolocalisation** des adresses IP sur une carte.
- **Configuration** (`/uploads/config`) : types autorisés, limites, miniatures, stockage (voir **[Configuration](Configuration)**).

| Historique | Statistiques |
| --- | --- |
| ![Historique](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/historique.webp) | ![Statistiques](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/statistiques.webp) |

## Clés API et intégrations

**Paramètres → Clés API** (`/settings/api-keys`) : créez des clés avec permissions par type de fichier, récupérez la **configuration ShareX `.sxcu`** et un **QR code** pour l’application Android. Voir **[Clés API](Clés-API)**.

## Paramètres

- **Préférences** (`/settings/preferences`) : langue, mode d’affichage et taille des vignettes de la galerie, ouverture d’un fichier (plein écran ou fenêtre), détails affichés, tri, notifications. Elles sont gardées dans le navigateur.
- **Domaines** (`/settings/domains`) : URL de base des fichiers
- **Modules** (`/modules`) : liste des modules ; leur gestion est réservée aux administrateurs (voir **[Modules](Modules)**)
- **Compte** (`/account`)

## Modules

Les modules activés ajoutent leurs entrées au menu latéral, avec leur logo (par exemple **AI Image Gen**, **Clip Studio**, **Image de marque** et **Recherche inversée**), et leurs actions au menu contextuel de la galerie. Voir **[Modules](Modules)**, **[Clip Studio](Clip-Studio)** et **[Image de marque](Image-de-marque)**.

| Recherche inversée | Gestion des modules |
| --- | --- |
| ![Recherche inversée](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/recherche-inversee.webp) | ![Modules](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/modules.webp) |

## Outils

**Outils** (`/tools`) est ouvert sans compte. On y trouve un outil hébergé sur place, **Origine d’une image** (`/tools/origine-image`) : on y dépose ou colle une image pour lire ce qu’elle déclare (image générée ou capture, manifeste C2PA et sa signature, EXIF, XMP, paramètres de génération). Rien n’est enregistré.

![Origine d’une image](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/origine-image.webp)

La page mène aussi à deux services annexes : **Just Tools** (<https://just-tools.ascencia.re>) et **MCInfo** (<https://mcinfo.ascencia.re>).

## Administration (rôle admin)

La section **Administration** du menu latéral n’apparaît que pour les administrateurs. Chaque entrée mène à sa page :

- **Vue d’ensemble** (`/admin`) ;
- **Utilisateurs** (`/admin/users`) : comptes et rôles ;
- **Logs** (`/admin/logs`) : journal d’activité ;
- **Thème global** (`/admin/theme`) : voir ci-dessous ;
- **Configuration système** (`/admin/system`) ;
- **Modules** (`/admin/modules`) : installer, activer, régler ;
- **Comptes connectés** (`/admin/connections`) : comptes de publication YouTube, Facebook, Instagram et Threads, voir **[Comptes connectés et publication](Comptes-connectés)** ;
- **Sécurité** (`/admin/security`).

### Thème global

Il n’y a qu’un thème, celui du site : pas de thème par compte. L’administrateur y règle le **mode** proposé par défaut (clair, sombre ou système) et les **couleurs**, en partant de l’une des 42 palettes ou en retouchant chaque couleur, pour le clair et pour le sombre. Les tailles, les polices et les espacements ne se règlent pas. Chaque visiteur peut ensuite choisir clair, sombre ou système avec le bouton du menu latéral ; ce choix reste dans son navigateur.

![Thème global](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/theme-global.webp)

## Pages publiques

L’accueil (`/`), le catalogue, les outils, la connexion et les pages d’information partagent le même dessin : photos de nature, titres en Fraunces, boutons en pastille.

![Accueil](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/accueil.webp)

## Connexion

Connexion par identifiant et mot de passe (mode intégré) ou via Ascencia ID, selon la configuration. Deux rôles : **admin** et **user**. Voir **[Configuration](Configuration)**.

![Page de connexion](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/connexion.webp)

➡️ Pour brancher un client d’envoi : **[Clés API](Clés-API)**, puis **[Windows](Configuration-Windows)**, **[Linux](Configuration-Linux)** ou **[Android](Application-mobile)**.
