# ShareX Manager – Wiki

<img src="https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/logo.png" alt="" width="72" height="72" align="right" />

**ShareX Manager** est le point de chute de vos captures d’écran, sur votre propre serveur. [ShareX](https://getsharex.com) (Windows), [Flameshot](https://flameshot.org) avec `fu` (Linux) ou l’application Android envoient ; ShareX Manager range les fichiers, génère les miniatures et renvoie un **lien public prêt à partager**.

> 🔗 **Démo** : <https://sxm.ascencia.re> · **Site** : <https://pedrokarim.github.io/sharex-manager/> · **Dépôt** : <https://github.com/pedrokarim/sharex-manager>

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
- 🧩 **Modules** activables : traitements automatiques à l’envoi (filigrane, redimensionnement, recadrage), **AI Image Gen** (studio de génération d’images), **Clip Studio** (éditeur de clips vidéo avec export MP4 dans le navigateur) et **Recherche inversée** (plusieurs moteurs interrogés d’un coup).
- 🔎 **Outils publics**, ouverts sans compte : « Origine d’une image » lit ce qu’un fichier déclare (C2PA, EXIF, XMP).
- 🔒 **Authentification** intégrée (comptes créés par l’administrateur) ou via **Ascencia ID** (OIDC).
- 🎨 **Thème global** réglé par l’administrateur (mode et couleurs, 42 palettes) ; chaque navigateur choisit clair, sombre ou système. Interface en français et en anglais, adaptée au mobile.

## Stack technique

Next.js 16.3 (App Router, Turbopack) · React 19 · **Bun** · better-auth · Tailwind CSS 4 · shadcn/ui · Framer Motion · Sharp · Zod 4 · TypeScript 7 · Vitest · Mediabunny et Piper (Clip Studio) · Expo 54 (application Android). Stockage en **fichiers JSON + SQLite** (`bun:sqlite`). Détails dans **[Architecture](Architecture)**.
