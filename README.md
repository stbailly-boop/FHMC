# FHMC
Site de statistiques sur FHMC et le South Troopers Festival

## Utilisation

Tout le site tient dans [index.html](index.html) (Tailwind CSS, PapaParse et Chart.js via CDN).
Les données sont chargées dynamiquement depuis le Google Sheets publié (CSV).

Pour le voir en local, servez le dossier en HTTP (`python3 -m http.server`) puis ouvrez
`http://localhost:8000` : ouvert directement en `file://`, le navigateur bloque le chargement
du Google Sheets (CORS). Dans ce cas, le bouton « Charger un CSV local » permet d'utiliser un export CSV.
