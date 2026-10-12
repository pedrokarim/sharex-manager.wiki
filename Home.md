# ShareX Manager – Wiki

<img src="https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/logo.png" alt="" width="72" height="72" align="right" />

**ShareX Manager** est le point de chute de vos captures d’écran, sur votre propre serveur. [ShareX](https://getsharex.com) (Windows), [Flameshot](https://flameshot.org) avec `fu` (Linux) ou l’application Android envoient ; ShareX Manager range les fichiers, génère les miniatures et renvoie un **lien public prêt à partager**.

> 🔗 **Site** : <https://pedrokarim.github.io/sharex-manager/> · **Dépôt** : <https://github.com/pedrokarim/sharex-manager>

![Galerie de ShareX Manager](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/galerie.webp)

## Par où commencer ?

| Vous voulez… | Page |
| --- | --- |
| Installer le serveur | **[Installation](Installation)** |
| Régler l’authentification, les types, limites et domaines | **[Configuration](Configuration)** |
| Découvrir l’interface | **[Fonctionnalités](Fonctionnalités)** |
| Créer une clé et brancher ShareX | **[Clés API](Clés-API)** |
| Envoyer depuis Windows | **[Windows (ShareX)](Configuration-Windows)** |
| Envoyer depuis Linux | **[Linux (Flameshot + fu)](Configuration-Linux)** |
| Envoyer depuis Android | **[Application mobile](Application-mobile)** |
| Monter, exporter et publier des clips | **[Clip Studio](Clip-Studio)** |
| Donner une direction artistique à une chaîne | **[Image de marque](Image-de-marque)** |
| Relier YouTube, Facebook, Instagram, Threads | **[Comptes connectés et publication](Comptes-connectés)** |
| Intégrer l’API | **[Référence API](Référence-API)** |
| Utiliser ou écrire des modules | **[Modules](Modules)** |
| Mettre en production | **[Déploiement](Déploiement)** |
| Comprendre le code | **[Architecture](Architecture)** |
| Résoudre un problème | **[FAQ / Dépannage](FAQ)** |

## Fonctionnalités clés

- 🖼️ **Galerie** en grille, en liste ou en détails, regroupée par mois, avec recherche, favoris, frise chronologique, et une visionneuse en plein écran ou en fenêtre.
- 🔗 **Liens publics par défaut** : chaque capture envoyée est immédiatement partageable. Une capture peut être rendue privée depuis l’interface ; elle n’est alors visible que connecté.
- 🗂️ **Albums et catalogue public** : un album est privé, public par lien, ou public et présenté dans le catalogue, sans rien exposer d’autre.
- 🔑 **Clés API** avec permissions par type de fichier, configuration `.sxcu` générée pour ShareX (et `fu`), QR code pour l’application Android.
- 📊 **Historique et statistiques** des envois.
- 🧩 **Modules** activables : traitements automatiques à l’envoi (filigrane texte ou logo d’une image de marque, redimensionnement, recadrage), **AI Image Gen** (studio de génération d’images), **Clip Studio** (éditeur de clips vidéo avec bibliothèque d’animations, transitions et caméras, assistant qui cherche les images et vérifie les faits, rendu MP4 dans le navigateur), **Image de marque** (palette, polices, logos, filigrane, carton de fin et modèles de publication d’une chaîne) et **Recherche inversée** (plusieurs moteurs interrogés d’un coup).
- 📤 **Publication** : chaque export de Clip Studio a sa fiche (couverture, sous-titres, crédits, textes par service) et part vers les **comptes connectés** : YouTube, Facebook, Instagram et Threads (X annoncé), avec vos propres applications Google et Meta.
- 🔎 **Outils publics**, ouverts sans compte : « Origine d’une image » lit ce qu’un fichier déclare (C2PA, EXIF, XMP).
- 🔒 **Authentification** intégrée (comptes créés par l’administrateur) ou via **Ascencia ID** (OIDC).
- 🎨 **Thème global** réglé par l’administrateur (mode et couleurs, 42 palettes) ; chaque navigateur choisit clair, sombre ou système. Interface en français et en anglais, adaptée au mobile.

## Stack technique

Next.js 16.3 (App Router, Turbopack) · React 19 · **Bun** · better-auth · Tailwind CSS 4 · shadcn/ui · Framer Motion · Sharp · Zod 4 · TypeScript 7 · Vitest · Mediabunny et Piper (Clip Studio) · Expo 54 (application Android). Stockage en **fichiers JSON + SQLite** (`bun:sqlite`). Détails dans **[Architecture](Architecture)**.
