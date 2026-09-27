# Application mobile

L’application **ShareX Manager Mobile** envoie des images depuis un téléphone Android vers votre serveur. Son code est dans `sharex-mobile/` (projet **Expo / React Native** du même dépôt, versionné indépendamment du serveur ; version actuelle des manifestes : `1.0.0`, pas encore publiée comme release).

## Fonctionnalités

- Envoi depuis la galerie du téléphone ou l’appareil photo.
- Réception d’images **partagées** depuis d’autres applications (menu Partager d’Android).
- **Captures automatiques** : option qui envoie les nouvelles captures d’écran en arrière-plan, avec une notification permanente (module natif Android `sharex-screenshot-upload`).
- Configuration du serveur et de la clé API, conservée dans le stockage sécurisé (`expo-secure-store`), par saisie ou par **QR code**.
- Galerie des images envoyées, historique et écran de statistiques.

## Stack

React Native 0.81 avec **Expo 54**, React 19, TypeScript, React Navigation (onglets et pile), `expo-secure-store`, `expo-camera`, `expo-image-picker`, `expo-media-library`, `expo-share-intent`, `expo-sharing`, `expo-notifications`, `expo-screen-capture`, `react-native-chart-kit`. Builds via **EAS** (`eas.json`, profils `development`, `preview`, `production-apk`, `production`). Le module natif demande un build de développement ou de production : Expo Go ne suffit pas pour tout tester.

## Appairage par QR code

1. Sur le serveur : **Paramètres → Clés API**, ouvrez une clé, onglet **« QR Code Mobile »**.
2. Le QR encode :
   ```json
   { "type": "sharex-mobile-config",
     "version": "1.0.0",
     "serverUrl": "<url du serveur>",
     "apiKey": "<sk_…>",
     "permissions": { "uploadImages": true, "uploadText": false, "uploadFiles": true } }
   ```
3. Dans l’application, ouvrez le scanner de QR code et scannez. L’application vérifie `type === "sharex-mobile-config"`, puis enregistre l’URL et la clé.
4. Les envois partent ensuite vers **`/api/upload`** avec l’en-tête `x-api-key`, selon les permissions de la clé. Comme tout envoi par clé, les fichiers sont **publics par défaut** (lien partageable).

## Versions et builds

- Version publique : `expo.version` dans `sharex-mobile/app.json`, identique à `sharex-mobile/package.json`.
- Tags : `mobile-vX.Y.Z` ; changelog : `sharex-mobile/CHANGELOG.md`.
- Les compteurs natifs (`versionCode`, `buildNumber`) sont gérés par EAS.
- Identifiant Android : `re.ascencia.sharexmanager`.

➡️ Voir **[Clés API](Clés-API)** pour générer la clé et son QR code.
