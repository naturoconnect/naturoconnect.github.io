# naturoconnect.github.io

Fichiers servis à la racine de https://naturoconnect.github.io/.

- `.well-known/apple-app-site-association` : autorise des liens https à ouvrir directement une app iOS (Universal Links). Aujourd'hui : PALia (`HC8X4PJH8R.io.palia.app`), pour les liens d'invitation `/palia-site/rejoindre…`.

Une autre app qui voudrait ses propres liens doit **ajouter** une entrée dans `details` : un seul fichier sert toutes les apps du domaine.
Ce dépôt est mis à jour depuis le dépôt de PALia (`npm run site`), qui ne remplace que les fichiers qu'il fournit.
