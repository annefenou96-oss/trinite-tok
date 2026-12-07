# TRINITÉ TOK — site web avec serveur

Cette version transforme le fichier HTML fourni en une application web avec serveur Node.js :
- inscription et connexion avec mots de passe hachés ;
- publication de vidéos jusqu'à 100 Mo ;
- flux commun des vidéos publiées ;
- fichiers vidéo servis depuis le serveur.

## Lancer sur un ordinateur

1. Installer Node.js 20 ou plus récent.
2. Ouvrir un terminal dans ce dossier.
3. Installer les dépendances : `npm install`
4. Définir une clé secrète longue :
   - Linux/macOS : `export JWT_SECRET="$(openssl rand -hex 32)"`
   - Windows PowerShell : `$env:JWT_SECRET = [guid]::NewGuid().ToString() + [guid]::NewGuid().ToString()`
5. Lancer : `npm start`
6. Ouvrir `http://localhost:3000`.

## Mettre le site en ligne pour le partager

Il faut déployer ce dossier sur un hébergeur Node.js (par exemple Render, Railway ou un VPS), puis connecter un domaine ou utiliser l'adresse HTTPS fournie par l'hébergeur.

Variables d'environnement obligatoires :
- `JWT_SECRET` : secret aléatoire d'au moins 32 caractères.
- `NODE_ENV=production` recommandé.
- `DATA_DIR` : dossier persistant pour `db.json`.
- `UPLOAD_DIR` : dossier persistant pour les vidéos.
- `PORT` : fourni automatiquement par la plupart des hébergeurs.

**Important :** configure un disque/volume persistant pour `DATA_DIR` et `UPLOAD_DIR`. Sans stockage persistant, les comptes et vidéos peuvent être perdus lors d'un redéploiement ou redémarrage selon l'hébergeur. Pour un grand réseau social, il faudra ensuite un stockage objet/CDN, une base de données robuste, modération, signalement, suppression de compte, limites anti-abus et sauvegardes.

## Limites de cette première version

- Les vidéos sont stockées sur le serveur ; ce n'est pas encore une infrastructure à grande échelle.
- Les likes/commentaires/abonnements affichés dans l'interface ne sont pas encore synchronisés entre tous les appareils.
- Le LIVE et la messagerie sont des écrans de préparation, pas des services actifs.
- Les 50 éléments de démonstration sont des visuels animés avec narration vocale générée par le navigateur, pas des vidéos téléchargées.
- Le navigateur doit être en HTTPS pour les fonctions sensibles comme la caméra sur la plupart des téléphones.

Ne publie jamais de secrets dans le code source ou dans un dépôt public.


## Réglages Render recommandés

- Build Command : `npm install`
- Start Command : `npm start`
- Environment : `Node`
- Variables d'environnement :
  - `JWT_SECRET` : une longue valeur aléatoire secrète (à générer dans Render, ne pas la publier).
  - `DATA_DIR=/var/data`
  - `UPLOAD_DIR=/var/data/uploads`
- Pour conserver les comptes et vidéos, attacher un disque persistant au service avec le point de montage `/var/data`. Les disques persistants Render nécessitent un service payant.
