# PN de France – pages de l'appli

Pages de l'application Android **PN de France**, téléchargées automatiquement par l'appli
pour la mettre à jour sans réinstaller l'APK.

- `www/manifest.json` : liste des fichiers et leur empreinte SHA-256.
- L'appli vérifie ce fichier à chaque ouverture et télécharge les pages modifiées.

Ne pas modifier à la main : ce dépôt est rempli par `tools/publish_web.py` depuis le dépôt de l'appli.
