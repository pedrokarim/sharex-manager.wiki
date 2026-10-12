# FAQ / Dépannage

## Installation et lancement

**« Quelle version de Bun ? »** Bun 1.3 ou plus récent. L’image Docker épingle Bun 1.3.14 : Next.js 16.3 ne se construit pas avec un Bun plus ancien. Node.js n’est pas nécessaire pour le serveur.

**« Comment créer le premier compte ? »** Avec `bun run setup`, qui demande le premier administrateur en mode intégré. L’inscription libre est fermée.

**« J’ai perdu mon mot de passe. »** `bun scripts/auth-set-password.ts <username> [mot-de-passe]` ; sans mot de passe, un mot de passe fort est généré et affiché.

**« Le port n’est pas le bon. »** Il vient de `PORT` (défaut `3000`). Gardez `PORT`, `AUTH_URL` et `NEXT_PUBLIC_API_URL` cohérents ; `bun run setup` les écrit ensemble.

**« `AUTH_URL` ou `NEXTAUTH_URL` ? »** `AUTH_URL`. L’authentification repose sur better-auth ; `NEXTAUTH_URL` n’est pas lu.

**« La connexion est refusée (403) depuis une autre adresse. »** better-auth refuse les requêtes dont l’origine n’est pas dans la liste de confiance (`AUTH_URL`, `NEXT_PUBLIC_API_URL`, `https://<NEXT_PUBLIC_APP_DOMAIN>`, et `http://localhost:<PORT>` en développement). Ouvrez l’application à l’une de ces adresses.

**« Les liens copiés pointent vers `localhost`. »** Les `NEXT_PUBLIC_*` sont figés dans le bundle client au build. Corrigez `.env`, puis reconstruisez (`bun run build` ou l’image Docker).

**« `bun test` ne trouve pas les tests. »** Utilisez `bun run test`, qui lance Vitest.

## Uploads

**« Mes captures sont-elles publiques ? »** Oui, par défaut : c’est le principe, l’URL renvoyée est faite pour être partagée. Pour restreindre un fichier, rendez-le privé dans la galerie ; un visiteur non connecté verra alors une image « accès non autorisé ».

**« 401 Clé API manquante. »** L’en-tête `x-api-key` est absent. ShareX et `fu` l’envoient si le `.sxcu` est correct.

**« 403 Clé API invalide ou permissions insuffisantes. »** Clé inconnue, **expirée**, ou sans la permission du type de fichier (images, documents, autres fichiers). Recréez une clé avec les bonnes permissions.

**« 411 Taille de l’envoi non annoncée. »** Le client n’a pas envoyé de `Content-Length`. Le serveur l’exige avant de lire le fichier.

**« 413 / La taille du fichier dépasse la limite. »** Voir `limits.maxFileSize` (en **Mo**) dans **[Configuration](Configuration)**. Pour Clip Studio, la limite est celle du module (95 Mo).

**« Type de fichier non supporté / type non autorisé. »** L’extension n’est pas prise en charge (images : jpg, jpeg, png, gif, webp ; documents : pdf, doc, docx, txt ; archives : zip, rar), **ou** la famille est désactivée dans **Uploads → Configuration**.

**« Fichier trop petit. »** `minFileSize` est en **Ko**.

**« Un fichier avec ce nom existe déjà. »** `storage.replaceExisting` vaut `false` et le nom est déjà pris. Gardez `{random}` dans `filenamePattern` (ex. `{timestamp}-{random}-{original}`).

**« Pas de miniature. »** Seules les **images** en ont une, et seulement si `thumbnails.enabled` vaut `true`.

## Modules

**« Un module renvoie 403 Réservé aux administrateurs. »** La gestion des modules (installer, activer, désactiver, supprimer, régler) est réservée aux administrateurs, de même que toute fonction de module absente de la table `functions` de son `module.json`. Voir **[Modules](Modules)**.

**« Je ne peux pas désactiver le bac à sable de Codex. »** C’est voulu : ce choix ne se fait que sur le serveur, avec `AI_IMAGE_GEN_ALLOW_UNSANDBOXED=1`.

**« Codex n’est pas connecté dans Docker. »** `docker compose exec sharex-manager codex login --device-auth`, une seule fois ; la session est gardée dans le volume `codex-home`.

**« Une chaîne YouTube se déconnecte au bout d’une semaine. »** L’application Google est restée en statut « Test » : Google fait alors expirer les jetons au bout de sept jours. Passez-la « En production » (voir **[Comptes connectés](Comptes-connectés)**).

**« Instagram ou Threads n’arrive pas à récupérer la vidéo. »** Ces services téléchargent eux-mêmes le fichier sous `/api/connections/media/` : l’instance doit être joignable depuis Internet en HTTPS, à l’adresse de `AUTH_URL`, et ce chemin exempté des défis anti-robots (Cloudflare).

**« Le serveur ne fait pas le rendu de mes clips. »** C’est voulu : Clip Studio rend le MP4 dans le navigateur (WebCodecs) et n’envoie au serveur que le fichier final. Gardez la page ouverte jusqu’à la fiche de l’export ; la quitter pendant le rendu demande confirmation.

**« Les voix de Clip Studio ne sont pas disponibles. »** Le moteur Piper et la voix par défaut sont téléchargés au démarrage du serveur, les autres voix à la demande : le serveur doit pouvoir joindre GitHub et Hugging Face.

## Intégration bureau et mobile

- **Windows, Linux, Android** : suivez **[Windows](Configuration-Windows)**, **[Linux](Configuration-Linux)** et **[Application mobile](Application-mobile)**.
- **Linux, pas d’URL renvoyée** : `fu` a besoin de **`jq`** (`sudo apt install jq`).

## Sécurité

**Mes captures sont-elles publiques ?** Oui, par défaut : c’est le principe du service, chaque capture envoyée donne un lien partageable. Une capture marquée privée dans l’interface n’est plus servie qu’aux personnes connectées ; un visiteur voit une image de remplacement, et sa miniature n’est plus accessible. Les caches (Cloudflare, navigateurs) gardent une capture publique une heure au plus, si bien qu’une capture rendue privée cesse d’être servie dans l’heure.

**Qui peut modifier quoi ?** L’inscription libre est fermée. Les réglages, les modules et les comptes sont réservés aux administrateurs ; chaque route de l’API vérifie elle-même la session et le rôle, et un test fait échouer la suite si une route n’a aucun contrôle.

**Déploiement exposé à Internet ?** Suivez [la sécurité du déploiement](https://github.com/pedrokarim/sharex-manager/blob/main/docs/security.md) : application derrière un proxy, port limité à la boucle locale, secrets hors du dépôt.

## Déploiement

- **Mises à jour automatiques** : `bun run deploy:cron` via cron, voir **[Déploiement](Déploiement)**.
- **Sauvegardes** : `uploads/`, `data/`, `config/`, `module-data/`.

> Une question non couverte ? Ouvrez une issue : <https://github.com/pedrokarim/sharex-manager/issues>.
