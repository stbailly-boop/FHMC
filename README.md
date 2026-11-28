# FHMC
Site de statistiques sur FHMC et le South Troopers Festival

## Utilisation

Tout le site tient dans [index.html](index.html) (Tailwind CSS, PapaParse et Chart.js via CDN).
Il affiche les statistiques calculées à partir de [data.csv](data.csv), lu par tous les visiteurs.

Note : `data.csv` est public, comme le dépôt.

Aperçu local : `python3 -m http.server`, puis `http://localhost:8000`.

## Publier le site (GitHub Pages)

1. Ouvrir <https://github.com/stbailly-boop/FHMC/settings/pages>.
2. Source : **Deploy from a branch**, branche **main**, dossier **/ (root)**, puis **Save**.
3. Après 1 à 2 minutes, le site est disponible sur <https://stbailly-boop.github.io/FHMC/>.

## Mettre à jour les données (propriétaire uniquement)

Seul un compte ayant les droits d'écriture sur le dépôt peut modifier `data.csv`.

### 1. Créer un jeton GitHub

1. Aller sur <https://github.com/settings/personal-access-tokens/new>
   (Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token).
2. Donner un nom (ex. « FHMC données ») et choisir une expiration (ex. 90 jours).
3. **Repository access** : *Only select repositories*, puis `stbailly-boop/FHMC`.
4. **Permissions → Repository permissions** : *Contents* = **Read and write**. Laisser le reste vide.
5. Cliquer sur **Generate token** et copier le jeton (`github_pat_…`) immédiatement : GitHub ne l'affiche qu'une fois.
   Le conserver dans un gestionnaire de mots de passe ; en créer un nouveau quand il expire.

### 2. Charger les nouvelles données

1. Sur le site, en bas de page, cliquer sur **Espace propriétaire** et coller le jeton.
   GitHub vérifie les droits d'écriture ; le jeton reste dans l'onglet (sessionStorage), n'est envoyé qu'à
   `api.github.com` et disparaît à la fermeture de l'onglet.
2. Cliquer sur **Mettre à jour les données (CSV)** et choisir le fichier CSV.
   Il est validé puis enregistré dans `data.csv` par un commit.
3. Les visiteurs voient la mise à jour en 1 à 2 minutes.

## Arrêter la publication de l'ancien Google Sheet

Les données sont désormais dans `data.csv`. Pour que l'ancienne URL du Sheet (visible dans l'historique git)
ne donne plus accès aux données : Google Sheets → **Fichier → Partager → Publier sur le Web → Arrêter la publication**.
