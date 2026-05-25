# Amitié TV APK de test

URL intégrée dans l'application :
https://ser-headphones-media-arlington.trycloudflare.com

## Générer l'APK sans Android Studio avec GitHub Actions

1. Crée un nouveau dépôt GitHub privé ou public.
2. Envoie tout le contenu de ce dossier dans le dépôt.
3. Va dans l'onglet **Actions**.
4. Lance le workflow **Build Amitie TV APK**.
5. À la fin, télécharge l'artifact **amitie-tv-debug-apk**.
6. Décompresse l'artifact et installe `app-debug.apk` sur ton téléphone.

Important : cette APK est une version debug pour test. Pour publier sur Play Store, il faudra générer une version release signée.

## Changer l'URL du site

Modifier le fichier :
app/src/main/java/mg/amitietv/app/MainActivity.java

Changer :
private static final String SITE_URL = "https://ser-headphones-media-arlington.trycloudflare.com";
