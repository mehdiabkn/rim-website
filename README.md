# Rim — site & pages légales

Site statique (HTML/CSS pur, sans dépendances) pour l'application **Rim** (éditée par ABK GROUP),
hébergé sur **GitHub Pages**.

## Pages
- `index.html` — présentation de l'app
- `mentions-legales.html`
- `confidentialite.html` — politique de confidentialité
- `cgu.html` — conditions d'utilisation
- `cgv.html` — conditions de vente (abonnements)
- `support.html` — support / FAQ

## À compléter
Certaines mentions légales dépendent du registre et sont marquées **« À COMPLÉTER »** dans
`mentions-legales.html` : forme juridique, capital social, SIREN/SIRET, RCS, TVA, siège social,
directeur de la publication. Remplacez-les, puis `git commit` + `git push`.

Vérifiez aussi l'adresse e-mail de contact (`contact@groupeabk.com`) et le lien de téléchargement
App Store dans `index.html`.

## Développement
Aucun build : ouvrez les fichiers `.html` directement, ou servez le dossier
(`python3 -m http.server`). Le fichier `.nojekyll` désactive le traitement Jekyll de GitHub Pages.
