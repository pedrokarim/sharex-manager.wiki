# ShareX Manager — Wiki

**ShareX Manager** est une application web auto-hébergée pour gérer vos uploads [ShareX](https://getsharex.com) / [Flameshot](https://flameshot.org) : galerie d'images, statistiques, gestion de fichiers, clés API, albums publics, modules de traitement d'image, et une application mobile compagnon.

> 🔗 **Démo en ligne** : <https://sxm.ascencia.re> · **Site / docs** : <https://pedrokarim.github.io/sharex-manager/> · **Dépôt** : <https://github.com/pedrokarim/sharex-manager>

![Accueil ShareX Manager](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/website/img/home.png)

## Par où commencer ?

| Vous voulez… | Page |
| --- | --- |
| Installer le serveur | **[Installation](Installation)** |
| Régler types/limites/domaines/miniatures | **[Configuration](Configuration)** |
| Découvrir l'interface | **[Fonctionnalités](Fonctionnalités)** |
| Créer une clé et brancher ShareX | **[Clés API](Clés-API)** |
| Uploader depuis Windows | **[Windows (ShareX)](Configuration-Windows)** |
| Uploader depuis Linux | **[Linux (Flameshot + fu)](Configuration-Linux)** |
| Uploader depuis mobile | **[Application mobile](Application-mobile)** |
| Intégrer l'API | **[Référence API](Référence-API)** |
| Étendre avec des plugins | **[Modules](Modules)** |
| Mettre en production | **[Déploiement](Déploiement)** |
| Comprendre le code | **[Architecture](Architecture)** |
| Résoudre un problème | **[FAQ / Dépannage](FAQ)** |

## Fonctionnalités clés

- 🖼️ **Galerie d'images** — visualisez et gérez tous vos fichiers, avec miniatures
- 🗂️ **Albums & catalogue public** — organisez vos images et partagez des albums publics
- 📊 **Statistiques** — volume, types, géolocalisation, croissance dans le temps
- 🔑 **Clés API** — permissions par clé (images / texte / fichiers), expiration
- 🔒 **Sécurité** — authentification, fichiers « sécurisés », rôles admin/utilisateur
- 🧩 **Modules** — plugins de traitement d'image (crop, resize, watermark, AI…)
- 📱 **Multi-appareils** — ShareX (Windows), `fu`/Flameshot (Linux), app mobile (QR)
- 🎨 **Thème clair/sombre** entièrement personnalisable

## Stack technique

Next.js 16 (App Router) · React 19 · NextAuth v5 · **Bun** · Sharp · Tailwind CSS v4 · shadcn/ui · Zod · stockage **fichiers JSON + SQLite** (`bun:sqlite`). Détails dans **[Architecture](Architecture)**.
