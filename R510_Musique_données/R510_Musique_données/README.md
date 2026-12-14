# Jeu de données du sujet Musique

Ce dossier contient les données du sujet 3 du projet R5.10. Ce sont les 200 premières places des classements quotidiens Top 200 publiés par Spotify, du 2017-01-01 au 2021-12-31, pour le classement mondial et quelques pays. Le jeu a été construit le 2026-12-12.

Les données viennent du jeu [Spotify Charts](https://www.kaggle.com/datasets/dhruvildave/spotify-charts) publié sur Kaggle, qui rassemble tous les classements Top 200 et Viral 50 publiés par Spotify. Seul le Top 200 est gardé ici, avec des colonnes renommées en français.

Les données ne sont chargées dans aucune base. Le choix du SGBD, la structure et le script d'import font partie de votre travail.

## Fichier

`classements.csv.gz` contient 1 802 936 lignes, une par titre, par jour et par pays. Il est encodé en UTF-8, avec une virgule comme séparateur.

| Pays | Lignes | Premier jour | Dernier jour |
| --- | --- | --- | --- |
| monde | 362 182 | 2017-01-01 | 2021-12-20 |
| France | 358 390 | 2017-01-01 | 2021-11-30 |
| Belgique | 358 390 | 2017-01-01 | 2021-11-30 |
| États-Unis | 364 184 | 2017-01-01 | 2021-12-31 |
| Royaume-Uni | 359 790 | 2017-01-01 | 2021-12-07 |

Le fichier compte 23 243 titres différents et 6 329 valeurs différentes dans la colonne `artiste`.

## Colonnes

| Colonne | Description |
| --- | --- |
| `date` | Jour du classement, au format AAAA-MM-JJ |
| `pays` | Pays du classement, ou `monde` pour le classement mondial |
| `rang` | Position du titre ce jour-là, de 1 à 200 |
| `titre` | Titre du morceau |
| `artiste` | Artiste ou artistes, séparés par des virgules quand ils sont plusieurs |
| `spotify_id` | Identifiant Spotify du morceau. La page du titre est `https://open.spotify.com/track/` suivi de cet identifiant |
| `tendance` | Évolution par rapport au classement précédent, `montée`, `descente`, `stable` ou `nouvelle entrée` |
| `streams` | Nombre d'écoutes du titre ce jour-là dans ce pays |

## Points d'attention

Le `spotify_id` est l'identifiant le plus fiable d'un titre. Un même morceau peut apparaître avec des titres légèrement différents, et la colonne `artiste` mélange les artistes principaux et les invités.

Certains jours peuvent manquer dans un pays et un classement peut compter un peu moins de 200 titres. Vérifiez-le avant de calculer des moyennes.

Les streams d'un même titre ne s'additionnent pas entre pays et classement mondial car le classement mondial contient déjà les écoutes de chaque pays.

## Licence

Les classements sont publiés par Spotify et rassemblés sur Kaggle par un tiers. Ce jeu est réservé à un usage pédagogique. Citez la source sous la forme « Source : Spotify Charts, jeu de données Kaggle de Dhruvil Dave ».
