# Comptes connectés et publication

**Comptes connectés** (Administration, `/admin/connections`) relie des comptes de publication à l’instance : chaînes YouTube, pages Facebook, comptes Instagram professionnels, profils Threads. Clip Studio, Image de marque et les modules à venir s’en servent pour publier. Ce n’est pas un mode de connexion à ShareX Manager : l’identité des utilisateurs reste gérée par l’authentification habituelle.

La page est réservée aux administrateurs. On relie autant de comptes que l’on veut, service par service ; ceux à reconnecter passent en tête.

> Les captures montrent des comptes de démonstration d’une instance de test, sans lien avec un vrai service.

![Comptes connectés](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/comptes-connectes.webp)

## Services

| Service | Ce qui se publie | À savoir |
| --- | --- | --- |
| YouTube | Vidéos et shorts, tout de suite ou programmés ; gestion des vidéos ; bannière et filigrane de la chaîne ; premier commentaire, sous-titres, miniature | Projet Google Cloud ; suivi du quota quotidien |
| Facebook | Pages : Reel, vidéo, photo, message, tout de suite ou programmé ; premier commentaire, sous-titres, miniature | Application Meta de type Business |
| Instagram | Compte professionnel (créateur ou entreprise) : Reels et images ; premier commentaire ; couverture envoyée avec le Reel | Pas besoin de page Facebook ; l’instance doit être joignable en HTTPS |
| Threads | Messages, images et vidéos ; le premier commentaire est une réponse à sa propre publication | Application Threads à part ; l’instance doit être joignable en HTTPS |
| X | Annoncé | – |

Pour vos propres comptes, aucun de ces services ne demande de revue de l’application.

## Connecter un compte

« Connecter un compte » ouvre un parcours en six étapes dans un tiroir : le service, sa configuration au besoin, le niveau d’accès, l’autorisation dans une fenêtre surgissante, le choix des comptes trouvés (une autorisation peut en rapporter plusieurs), puis les suites. Le même parcours s’ouvre depuis l’écran **Publier** de Clip Studio et depuis la section **Publication** d’une image de marque. Les erreurs disent quoi faire.

La première connexion ne demande que le nécessaire pour publier. Pour poser un premier commentaire, « Autoriser les commentaires » relance plus tard la connexion d’un compte avec cette seule permission en plus.

![Connecter un compte](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/connecter-un-compte.webp)

## Configurer les applications

Chaque service demande une **application** créée chez lui, qui fournit un identifiant et un secret de client OAuth. Ils se donnent de deux façons :

1. dans l’environnement du serveur (`.env`), qui prime ;
2. sinon, dans la page, par « Réglages » sur la ligne du service : le secret y est chiffré et rangé dans `data/connections/apps.json`.

L’adresse de redirection de chaque service est fixe et tirée de `AUTH_URL` : `<AUTH_URL>/api/connections/<service>/callback` (`youtube`, `facebook`, `instagram`, `threads`). La page l’affiche, prête à copier, avec la marche à suivre du service.

| Variable | Rôle |
| --- | --- |
| `YOUTUBE_CLIENT_ID`, `YOUTUBE_CLIENT_SECRET` | Client OAuth Google (« Application Web ») |
| `FACEBOOK_CLIENT_ID`, `FACEBOOK_CLIENT_SECRET` | Identifiant et clé secrète de l’application Meta |
| `FACEBOOK_CONFIG_ID` | Identifiant de la configuration Facebook Login for Business |
| `FACEBOOK_EXTENDED_CONFIG_ID` | Facultatif : seconde configuration, avec les commentaires et les miniatures |
| `INSTAGRAM_CLIENT_ID`, `INSTAGRAM_CLIENT_SECRET` | « Instagram app ID » et « Instagram app secret » (pas ceux de l’application Meta) |
| `THREADS_CLIENT_ID`, `THREADS_CLIENT_SECRET` | « Threads App ID » et « Threads App secret » de l’application dédiée |
| `CONNECTIONS_ENCRYPTION_KEY` | Clé de chiffrement des jetons, 32 octets aléatoires en base64 |

Tout est facultatif : un service sans application reste simplement « à configurer ».

### YouTube (Google Cloud)

1. Créer un projet dans [Google Cloud Console](https://console.cloud.google.com/apis/credentials) et y activer **YouTube Data API v3**.
2. Écran de consentement OAuth : type « Externe », nom de l’application, adresse de contact.
3. Identifiants : « ID client OAuth », type « Application Web », avec l’adresse de redirection de la page comme URI de redirection autorisée.
4. Recopier l’identifiant et le secret dans la page, ou dans `YOUTUBE_CLIENT_ID` et `YOUTUBE_CLIENT_SECRET`.
5. **Passer l’application « En production »** : en statut « Test », Google fait expirer les jetons au bout de sept jours et la chaîne se déconnecterait chaque semaine. Sans vérification, Google affiche « application non validée » au consentement ; le propriétaire de l’instance peut l’accepter.

### Facebook (pages)

1. Sur [Meta for Developers](https://developers.facebook.com/apps/), avec le compte Facebook qui administre la Page : « Créer une application », cas d’usage « Manage everything on your Page » (application de type Business).
2. Dans ce cas d’usage, ajouter les autorisations `pages_manage_posts` et `pages_read_engagement`.
3. Facebook Login for Business, Paramètres : adresse de redirection OAuth valide = celle de la page ; laisser « Client OAuth login », « Web OAuth login » et « Enforce HTTPS » activés.
4. Facebook Login for Business, Configurations : créer une configuration avec le type de jeton « Jeton d’accès utilisateur » et les autorisations `pages_show_list`, `pages_read_engagement`, `pages_manage_posts` ; recopier son identifiant dans la page ou dans `FACEBOOK_CONFIG_ID`.
5. Paramètres, Général : recopier l’identifiant et la clé secrète de l’application, ou les définir dans `FACEBOOK_CLIENT_ID` et `FACEBOOK_CLIENT_SECRET`.
6. Conseillé : Paramètres, Avancé, Sécurité, activer « Exiger la clé secrète » ; ShareX Manager signe alors chaque appel.
7. Facultatif, pour les commentaires et les miniatures : une seconde configuration avec, en plus, `pages_manage_engagement` et `pages_read_user_content`, dans la page ou dans `FACEBOOK_EXTENDED_CONFIG_ID`.
8. Ne pas soumettre de revue. Si Meta demande de publier le cas d’usage, fournir l’icône, la politique de confidentialité (`<AUTH_URL>/legal/privacy`) et une adresse de suppression des données. Après la première publication, ouvrir la Page dans une fenêtre privée : une publication visible seulement de vous signale une application restée en mode Développement.

### Instagram (compte professionnel)

1. Passer le compte Instagram en compte professionnel (créateur ou entreprise), dans l’application Instagram.
2. Sur Meta for Developers, créer une application de type « Business », lui ajouter le cas d’usage « Manage messaging and content on Instagram », puis choisir « API setup with Instagram Login ».
3. « Generate access tokens » : « Add account » et se connecter avec le compte Instagram à publier.
4. « Set up Instagram business login » : ajouter l’adresse de redirection, puis vérifier dans « Business login settings » qu’aucune barre oblique n’a été ajoutée à la fin.
5. Recopier l’« Instagram app ID » et l’« Instagram app secret » dans la page, ou dans `INSTAGRAM_CLIENT_ID` et `INSTAGRAM_CLIENT_SECRET`.
6. Facultatif, pour le premier commentaire : vérifier que `instagram_business_manage_comments` figure dans le cas d’usage.

### Threads

1. Créer une application à part, sur [Meta for Developers](https://developers.facebook.com/apps/creation), avec le cas d’usage « Access the Threads API », sans portefeuille d’entreprise.
2. Personnaliser le cas d’usage : ajouter `threads_content_publish` et `threads_delete` (`threads_basic` est déjà là), et `threads_manage_replies` pour le premier commentaire.
3. Réglages du cas d’usage : recopier le « Threads App ID » et le « Threads App secret » (dans la page, ou dans `THREADS_CLIENT_ID` et `THREADS_CLIENT_SECRET`) et coller l’adresse de redirection dans « Valid OAuth Redirect URIs », identique au caractère près.
4. Rôles de l’application : inviter chaque profil Threads à connecter comme « Threads Tester », puis accepter l’invitation dans Threads (Paramètres, Compte, Autorisations des sites web).
5. Laisser l’application en développement : sans revue de Meta, elle publie pour les profils invités, ce qui suffit à une instance personnelle.

### Instagram et Threads vont chercher le fichier

Instagram et Threads téléchargent eux-mêmes chaque image ou vidéo, à une adresse temporaire de l’instance sous `/api/connections/media/`. L’instance doit donc être joignable depuis Internet, en HTTPS, à l’adresse de `AUTH_URL`. Derrière Cloudflare, exemptez ce seul chemin des défis anti-robots. La page signale une instance qui ne l’est pas (adresse locale, HTTP).

## Jetons

Les jetons sont chiffrés (AES-256-GCM) avec `CONNECTIONS_ENCRYPTION_KEY` (par exemple `openssl rand -base64 32`). Sans cette variable, la clé est dérivée de `AUTH_SECRET` : tout fonctionne, mais changer `AUTH_SECRET` oblige alors à reconnecter les comptes. Les jetons longue durée se prolongent seuls ; un compte dont l’accès est refusé passe « à reconnecter » et ses envois attendent.

Un module ne voit jamais un jeton : il demande une action (publier, lister les publications…), et le cœur l’exécute.

## La file de publication

- Chaque compte reçoit son propre envoi, **repris** après une coupure ou un redémarrage ; une publication dont la réponse s’est perdue n’est jamais doublée.
- **Programmation** par date : faite par le service quand il sait programmer, tenue par la file sinon.
- **Quotas** et limites propres à chaque service (durée, format, poids), vérifiés avant l’envoi.
- **Suites**, faites une fois la publication en ligne : premier commentaire, sous-titres, couverture. Une suite se réessaie après une coupure, et son échec ne fait jamais échouer la publication, qui garde un avertissement. Sur YouTube, le commentaire attend que la vidéo soit publique ou non répertoriée.

La fiche d’un compte montre ses publications, ses quotas et sa file d’envoi. Pour publier un clip, voir **[Clip Studio](Clip-Studio)**.

![Publier depuis Clip Studio](https://raw.githubusercontent.com/pedrokarim/sharex-manager/main/docs/images/clip-studio-publier.webp)

## Déconnecter un compte

La déconnexion efface le compte de l’instance et révoque le jeton chez le service quand il le permet (YouTube). Facebook, Instagram et Threads ne le permettent pas par leur API : retirez aussi l’application dans les réglages du service (intégrations professionnelles, applications et sites web, autorisations des sites web).
