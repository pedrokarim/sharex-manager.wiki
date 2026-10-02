# Modules

Les **modules** étendent ShareX Manager : traitements automatiques des images envoyées, analyse, ou véritables espaces de travail avec leurs propres pages (AI Image Gen, Clip Studio, Recherche inversée).

![Gestion des modules](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/modules.webp)

## Modules fournis

| Module | Catégorie | Rôle |
| --- | --- | --- |
| `Watermark` | Marque | Filigrane texte (position, opacité) appliqué aux images envoyées |
| `Resize` | Édition | Redimensionnement automatique (largeur, hauteur, qualité) |
| `crop` | Édition | Recadrage, avec une interface interactive |
| `reverse-search` | Analyse | **Recherche inversée** : plusieurs moteurs interrogés d’un coup |
| `ai-image-gen` | AI | **AI Image Gen**, studio de génération d’images |
| `clip-studio` | Vidéo | **Clip Studio**, éditeur de clips vidéo |
| `hello-world` | text | Module de démonstration, gabarit |

Les modules qui exportent `processImage` (`Watermark`, `Resize`, `crop`, et `hello-world`, qui renvoie l’image telle quelle) s’appliquent, une fois activés, à **chaque image envoyée** ; chacun dispose de 30 secondes, et une erreur laisse passer l’image d’origine.

## AI Image Gen

Studio de génération d’images (`/m/ai-image-gen`), avec les pages **Studio**, **Bibliothèque**, **Séries**, **Pipelines** et **Moteurs**.

![AI Image Gen](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/ai-image-gen.webp)

- **Moteurs** : soit des **agents CLI** déjà connectés sur le serveur (Codex CLI avec GPT Image 2, Gemini CLI avec Nano Banana, Claude Code, ou un moteur CLI personnalisé), ce qui consomme un abonnement plutôt qu’une facturation à l’image ; soit des **clés API** (OpenAI : GPT Image 1, DALL-E 3 ; Stability AI : Stable Diffusion XL ; Google AI : Gemini 2.5 Flash Image, Imagen 4). Les clés peuvent venir de l’environnement (`OPENAI_API_KEY`, `STABILITY_API_KEY`, `GOOGLE_API_KEY`), qui prime, ou être saisies dans le module.
- **Bac à sable de Codex** : lecture seule par défaut, ou écriture dans l’espace de travail. Le mode « sans bac à sable » ne peut être choisi dans l’interface que si le serveur définit `AI_IMAGE_GEN_ALLOW_UNSANDBOXED=1` : un agent détourné par un texte piégé pourrait sinon exécuter n’importe quelle commande sur le serveur.
- **Depuis la galerie** : « Retoucher dans le studio » (une image) et « S’en inspirer dans le studio » (jusqu’à quatre images de référence). Les images générées peuvent être envoyées dans la galerie.
- **Données** : `modules/ai-image-gen/data/` (historique, images, secrets), monté en volume dans Docker.
- **Droits** : la génération, l’historique, les séries et les pipelines sont ouverts aux comptes `user` ; la configuration des moteurs (clés, agents CLI, moteurs personnalisés) est réservée aux administrateurs.

L’image Docker embarque Codex CLI (version épinglée) avec son bac à sable `bwrap`. Connexion initiale, une seule fois :

```bash
docker compose exec sharex-manager codex login --device-auth
```

La session est conservée dans le volume `codex-home`, à traiter comme un secret.

## Clip Studio

Éditeur de clips vidéo (`/m/clip-studio`) : timeline multipiste, images, vidéos, textes animés et sons.

![Éditeur Clip Studio](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/clip-studio-editeur.webp)

- **Création** : partir de zéro, d’un **modèle** (quiz, top, diaporama) ou de l’**assistant IA**, qui s’appuie sur Codex pour monter le clip à partir d’une consigne. Depuis la galerie, « Créer un clip avec la sélection » monte jusqu’à 60 images.
- **Voix de synthèse** locales avec **Piper**, sans clé API : le moteur et la voix par défaut sont téléchargés au démarrage du serveur, les autres voix à la demande, chaque fichier étant vérifié par son empreinte SHA-256. Voix françaises sous licence libre, avec mention dans l’interface.
- **Musique libre de droits** : une sélection fournie avec le module, enrichie depuis **Openverse** (morceaux hébergés par Jamendo). Seules les licences **CC0** et **CC BY** sont admises ; le crédit est indiqué.
- **Sous-titres animés** mot par mot, calés sur la voix.
- **Export MP4 dans le navigateur** (H.264 via WebCodecs et **Mediabunny**) : rien n’est calculé sur le serveur, qui ne reçoit que le fichier final.
- **Médias** : envoyés par `/api/modules/clip-studio/upload`, jusqu’à 95 Mo (images, vidéos, sons).
- **Données** : `modules/clip-studio/data/` (projets, médias, exports), monté en volume dans Docker.

![Assistant de Clip Studio](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/clip-studio-assistant.webp)

## Recherche inversée

Module à pages (`/m/reverse-search`), qui remplace l’ancien `anime-trace`. On dépose, colle ou désigne une image (ordinateur, lien, fichier de la galerie par le menu contextuel) et plusieurs moteurs répondent côte à côte : **trace.moe** et **IQDB** sans rien configurer, **SauceNAO** avec sa clé gratuite, **Google Lens** et **Yandex** avec une clé SerpApi. Tous les moteurs, TinEye, ascii2d et Bing compris, s’ouvrent aussi dans un onglet avec l’image déjà transmise, par son adresse publique ou par un lien temporaire de trente minutes. Les recherches sont gardées dans un historique, sauf en mode éphémère, où rien n’est écrit sur le disque.

![Recherche inversée](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/recherche-inversee.webp)

## Chargement et gestion

- **Chargement** : les modules sont chargés au démarrage du serveur (`src/instrumentation.ts`, sans bloquer les premières requêtes), ce qui lance aussi leurs préparatifs (téléchargement des voix de Clip Studio…). À défaut, ils se chargent à la première utilisation.
- **Gestionnaire** : `src/lib/modules/module-manager.api.ts` (singleton `apiModuleManager`) ; types dans `src/types/modules.ts`. Chaque `module.json` est validé (Zod), puis le fichier `index.process.ts` des modules **activés** est importé ; ses fonctions exportées deviennent les « capacités » du module.
- **Gestion réservée aux administrateurs** : installer (archive `.zip`), activer, désactiver, supprimer un module et modifier ses réglages. L’installation lance `npm install` pour les `npmDependencies`. Interface : `/admin/modules` ; `/modules` liste les modules pour tous les comptes.
- **Pages** : montées sous `/m/<nom>/<chemin>` ; les `navItems` ajoutent des entrées au menu latéral, précédées du logo du module s’il en déclare un.

## Fonctions serveur et droits

L’interface d’un module appelle ses fonctions serveur par **`POST /api/modules/call-function`**. Chaque module déclare dans `module.json` une table **`functions`** qui liste ce qu’un compte `user` peut appeler :

```json
"functions": {
  "enqueueGeneration": "user",
  "getHistory": "user"
}
```

Toute fonction absente de cette table est **réservée aux administrateurs**. `initModule` et `processImage`, utilisées par le gestionnaire lui-même, ne peuvent pas être appelées de l’extérieur.

Les médias lourds ne passent pas par `call-function` (base64 dans du JSON) mais par `POST /api/modules/<nom>/upload`, ouvert seulement si le module déclare `uploads` (voir **[Référence API](Référence-API)**).

## Schéma de `module.json`

| Champ | Type | Rôle |
| --- | --- | --- |
| `name` | `string` | Identifiant unique (lettres, chiffres, `_`, `-`) ; route `/m/<name>` |
| `version`, `description`, `author` | `string` | Métadonnées |
| `enabled` | `boolean` | Module actif ou non |
| `entry` | `string` | Fichier d’entrée déclaré (doit exister) ; le serveur importe `index.process.ts` |
| `icon` | `string?` | Icône Lucide ou URL |
| `category` | `string?` | ex. `Édition`, `AI`, `Vidéo` |
| `hasUI` | `boolean` | Présence d’une interface de réglage |
| `supportedFileTypes` | `string[]` | Extensions traitées, ou `["*"]` |
| `settings` | `object` | Réglages, persistés dans `module.json` |
| `npmDependencies` | `object?` | Paquets npm installés dans le dossier du module |
| `pages` | `{ path, title, component }[]?` | Pages sous `/m/<name>/<path>` |
| `navItems` | `{ title, icon?, url? }[]?` | Entrées du menu latéral |
| `fileActions` | `object[]?` | Actions proposées sur les fichiers de la galerie (`id`, `label`, `fileTypes`, `maxFiles`, `page`, `params`…) |
| `functions` | `{ [nom]: "user" \| "admin" }?` | Fonctions ouvertes aux comptes `user` |
| `uploads` | `{ maxMb?, kinds? }?` | Autorise le dépôt de médias (`image`, `video`, `audio`) |
| `gallerySources` | `object[]?` | Contenus du module proposés dans la fenêtre « Ajouter » de la galerie et dans le sélecteur d’image (`id`, `label`, `kinds`, `list`, `import`) |
| `branding` | `{ logo, logoSmall?, accent? }?` | Logo du module, rangé dans son dossier (`branding/logo.png`) et servi par `GET /api/modules/<nom>/logo` |

Le guide complet d’écriture d’un module est dans [`modules/README.md`](https://github.com/pedrokarim/sharex-manager/blob/main/modules/README.md).
