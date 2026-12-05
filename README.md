# des — défaillances d'entreprises en Auvergne-Rhône-Alpes

Carte interactive réalisée sous QGIS et exportée avec l'extension **qgis2web** (Leaflet) :
départements d'Auvergne-Rhône-Alpes et défaillances d'entreprises.

## Ouvrir la carte

- En ligne : activer GitHub Pages (Settings > Pages > branche `main`), puis ouvrir `fest`.
- En local : ouvrir `fest` dans un navigateur (certains navigateurs exigent un petit serveur :
  `python -m http.server` dans ce dossier, puis http://localhost:8000/fest).

## Contenu

- `fest` : la page de la carte (langue, titre et description renseignés ; zoom du navigateur autorisé).
- Les autres fichiers (`*.js`, `css/`, `layers/`, `styles/`, `webfonts/`…) sont générés par qgis2web : à régénérer
  depuis QGIS plutôt qu'à modifier à la main.

Auteur : Wendyam Ariel Tiemtore.
