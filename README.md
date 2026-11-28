# FHMC
Site de statistiques sur FHMC et le South Troopers Festival

## Utilisation

Tout le site tient dans [index.html](index.html) (Tailwind CSS, PapaParse et Chart.js via CDN).
Il affiche les statistiques calculées à partir de [data.csv](data.csv), lu par tous les visiteurs.

**Mettre à jour les données (propriétaire uniquement)** : en bas de page, « Espace propriétaire », puis
collez un jeton GitHub *fine-grained* limité à ce dépôt (permission *Contents : Read and write*).
GitHub vérifie les droits d'écriture ; le jeton reste dans l'onglet (sessionStorage). Le bouton
« Mettre à jour les données (CSV) » commite alors `data.csv` : les visiteurs voient la mise à jour
en 1 à 2 minutes. Sans ce jeton, personne ne peut modifier les données.

Note : `data.csv` est public, comme le dépôt.

Aperçu local : `python3 -m http.server`, puis `http://localhost:8000`.
