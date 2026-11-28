# MARPOL PRO (MADJID) — Offline Android APK

Application hors-ligne complète de la convention **MARPOL 73/78 (2025–2030)** pour Chef Mécanicien (MV TITTERI / CNAN MED).

## Contenu du projet
- `www/index.html` : Application complète (FR/EN, Accueil MV TITTERI, Annexes I–VI, ORB Part I + modèles copiables, Certificats, Checklist PSC, Calculateur ECA, Sync Live).
- `www/home-banner.jpg` : Photo d'accueil du navire MV TITTERI.
- `assets/icon-only.png` : Icône personnalisée de l'application (1024×1024).
- `assets/splash.png` & `assets/splash-dark.png` : Écran de démarrage `MARPOL PRO (MADJID)` (2732×2732).
- `updates.json` : Base initiale des actualités MARPOL/OMI.
- `.github/workflows/build-apk.yml` : Compilation automatique du fichier Android APK.
- `.github/workflows/auto-news.yml` : Mise à jour quotidienne automatique des actualités MARPOL/OMI.

## Comment compiler l'APK sur GitHub
1. Créez ou ouvrez un dépôt **Public** sur GitHub.
2. Décompressez ce fichier ZIP et importez tous les fichiers/dossiers (`www`, `assets`, `.github`, `package.json`, `capacitor.config.json`, `updates.json`) dans le dépôt.
3. Ouvrez l'onglet **Actions** → **Build MARPOL Pro APK** (se lance automatiquement).
4. Une fois terminé (✅), téléchargez l'artefact **MARPOL-Pro-APK**, décompressez-le et installez `app-debug.apk` sur votre téléphone Android.
5. Activez aussi **Auto-Fetch MARPOL Updates** (Run workflow une première fois) pour recevoir automatiquement toutes les nouveautés MARPOL dès que vous êtes connecté à Internet.
