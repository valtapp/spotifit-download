# spotifit-download

Site de téléchargement de Spotifit Android et fichier de mise à jour.

## Le site

**https://valtapp.github.io/spotifit-download/**

La page affiche la version, la taille et le sha256 de l'APK. Le bouton **Télécharger l'APK** sert toujours la dernière version.

## Télécharger l'application

1. Ouvre https://valtapp.github.io/spotifit-download/ sur le téléphone.
2. Appuie sur **Télécharger l'APK**.
3. Ouvre le fichier téléchargé, depuis la notification ou l'application Fichiers.
4. Si Android le demande, autorise **Installer des applications inconnues** pour le navigateur.
5. Appuie sur **Installer**, puis ouvre Spotifit.

Lien direct de l'APK : https://github.com/valtapp/spotifit-download/releases/download/android-2.4.3/spotifit-android.apk

## Mise à jour automatique

L'application lit `spotifit-release.json` au démarrage. Si une version plus récente existe, elle télécharge l'APK et ouvre l'installateur Android. Rien à faire à la main.

Adresse du fichier : https://valtapp.github.io/spotifit-download/spotifit-release.json

Pour publier une nouvelle version :

1. Attache le nouvel APK à une release du dépôt.
2. Change `androidVersion`, `androidUrl`, `androidSizeMb` et `androidSha256` dans `spotifit-release.json`.
3. Envoie le changement sur `main`. Le site se met à jour tout seul.

Ne modifie pas la clé de signature de l'APK : Android refuse l'installation par-dessus si la clé change.

## Fichiers

- `index.html` : la page de téléchargement.
- `spotifit-release.json` : les informations lues par l'application.
- `.nojekyll` : empêche GitHub de transformer le site.

## Licence

Les APK ne viennent pas du Play Store. Le code de Spotifit est source-available et non commercial.
