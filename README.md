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

## Version anglaise
Le dossier `en/` contient la traduction anglaise de chaque page (même design, `../style.css`).
Pour les pages légales, la version française fait foi (mention en tête de chaque page anglaise).

| Français | Anglais |
| --- | --- |
| `index.html` | `en/index.html` |
| `cgu.html` | `en/terms.html` |
| `confidentialite.html` | `en/privacy.html` |
| `cgv.html` | `en/sales.html` |
| `mentions-legales.html` | `en/legal-notice.html` |
| `support.html` | `en/support.html` |
| `reinitialiser.html` | `en/reset.html` |

Chaque page renvoie vers son équivalent (lien « FR | EN » en pied de page, balises `hreflang` dans le
`<head>`). Toute modification d'une page française doit être reportée dans la page anglaise correspondante.

## À compléter
Certaines mentions légales dépendent du registre et sont marquées **« À COMPLÉTER »** dans
`mentions-legales.html` : forme juridique, capital social, SIREN/SIRET, RCS, TVA, siège social,
directeur de la publication. Remplacez-les, puis `git commit` + `git push`.

Vérifiez aussi l'adresse e-mail de contact (`contact@groupeabk.com`) et le lien de téléchargement
App Store dans `index.html`.

## Développement
Aucun build : ouvrez les fichiers `.html` directement, ou servez le dossier
(`python3 -m http.server`). Le fichier `.nojekyll` désactive le traitement Jekyll de GitHub Pages.
