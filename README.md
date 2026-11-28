# FHMC
Site de statistiques sur FHMC et le South Troopers Festival

## Utilisation

Tout le site tient dans [index.html](index.html) (Tailwind CSS, PapaParse et Chart.js via CDN).

**Aucune donnée n'est publiée avec le site.** À l'ouverture, on charge son fichier CSV (glisser-déposer
ou sélection) : il est lu uniquement dans le navigateur, jamais envoyé nulle part. La dernière version
est mémorisée sur l'appareil (bouton « Effacer les données de cet appareil » en bas de page).

Aperçu local : `python3 -m http.server`, puis `http://localhost:8000`.
