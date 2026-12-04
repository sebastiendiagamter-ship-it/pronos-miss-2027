# Pronos Miss France 2027 — comment modifier l'appli

- `index.html` (racine) : page d'accueil GitHub Pages (icône iPhone). Elle affiche l'appli Google Apps Script dans un cadre, garde la connexion (« pronosMemo »), les photos (« pronosPhotos ») et gère le partage iPhone.
- `app/index.html` : **l'appli elle-même (toute l'interface)**. Le serveur Apps Script (`doGet`) va la chercher ici à chaque ouverture (cache 60 s). Modifier ce fichier puis pousser sur `main` suffit : en ligne en 1 à 2 minutes, sans ouvrir l'éditeur Apps Script ni redéployer.
  - Le fichier doit garder `<title>Pronos Miss France 2027</title>`, se terminer par `</html>` et faire plus de 50 000 caractères, sinon le serveur reprend la copie de secours intégrée à Apps Script.
  - Tester avant de pousser : vérifier la syntaxe du `<script>` (par ex. `node --check` sur le contenu extrait) ; `google.script.run` n'existe que dans Apps Script.
- Partie serveur (`Code.gs` : données, Google Sheets, e-mails) : seulement dans l'éditeur Apps Script (projet 1XFa1v5MDeNIZZzEKafzIokO6WyCwMDuPLoe4LKdBnV1q90P7n3v-vbP5), puis Déployer > Gérer les déploiements > Modifier > Nouvelle version.
- Secours : `…/exec?local=1` force la copie intégrée à Apps Script.
