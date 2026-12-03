# Graphique Couche

[![QGIS](https://img.shields.io/badge/QGIS-3.28%E2%80%933.99-green)](https://qgis.org/)
[![Build ZIP](https://github.com/shenri52/qgis_plugin_graphique/actions/workflows/build-zip.yml/badge.svg)](https://github.com/shenri52/qgis_plugin_graphique/actions/workflows/build-zip.yml)

## Français

**Graphique Couche** est une extension QGIS qui transforme les données attributaires de **n'importe quelle couche vectorielle** en graphiques, avec aperçu avant export. Elle est accessible depuis **Extensions → Graphique Couche** et depuis une icône de la barre d'outils.

L'extension généralise un script de suivi du drainage (graphiques par EPCI et pour le département) : elle n'est plus liée à une couche ni à des noms de champs particuliers.

Un **[guide utilisateur pas à pas](GUIDE_UTILISATEUR.md)** (en français) détaille la création des graphiques, le rattachement spatial et les exports.

### Fonctionnalités

- **Données** : choix de la couche, d'un ou plusieurs champs X et du champ Y. Le premier champ X de la liste est l'axe ; les suivants définissent les séries. Faites glisser les champs pour modifier leur ordre.
- **Tri de l'axe X** : ordre croissant, décroissant, ordre de la couche ou tri par Y décroissant.
- **Calcul sur Y** : somme, moyenne, médiane, minimum, maximum, comptage ou aucune agrégation (une valeur par entité). Sans champ Y, les entités sont comptées.
- **Types de graphiques** : histogramme (barres), barres horizontales, barres empilées, courbe, aire, nuage de points, camembert et histogramme de distribution d'un champ Y.
- **Personnalisation** : titre, libellés des axes X et Y, bornes min/max des axes (automatiques si laissées vides), couleur principale et couleurs individuelles des séries, légende, grille, affichage des valeurs, rotation des étiquettes X, graduations entières sur Y et nombre de classes de l'histogramme.
- **Détection des bornes X** : bouton dédié qui calcule les bornes numériques à partir des données retenues après filtre et sélection. Pour un axe X numérique, les données hors des bornes saisies sont exclues du graphique.
- **Filtres** : expression QGIS avec constructeur d'expression et option « Entités sélectionnées uniquement ».
- **Aperçu** : affichage du graphique dans la fenêtre avant export ; en mode lot ou spatial, choix de la valeur à prévisualiser.
- **Export** : PNG, JPEG, SVG, PDF ou TIFF, dans le dossier choisi, avec résolution et dimensions réglables.
- **Mode lot** : un graphique par valeur d'un champ, avec possibilité d'ajouter un graphique global et d'ignorer certaines valeurs.
- **Rattachement spatial facultatif** à une couche polygonale, sans créer ni modifier de champ dans la couche source :
  - les sources polygonales sont affectées selon la plus grande surface d'intersection ;
  - les sources linéaires, selon la plus grande longueur d'intersection ;
  - les sources ponctuelles, selon leur point représentatif ;
  - en cas d'égalité de mesure, le polygone ayant le plus petit identifiant d'entité QGIS (FID) est retenu ;
  - les contacts de frontière sont également pris en compte lorsqu'aucun recouvrement de surface ou de longueur positif n'existe ; le plus petit FID départage alors les polygones concernés ;
  - une transformation de SCR est appliquée si les couches utilisent des SCR différents.
- Les entités sans correspondance sont exclues des totaux territoriaux. Elles peuvent alimenter un graphique distinct **HORS_ZONE** et un CSV de contrôle indiquant l'identifiant source et le motif de non-rattachement.
- **Nommage personnalisable** avec les balises : `{couche}`, `{x}`, `{y}`, `{type}`, `{agregation}`, `{valeur}`, `{xmin}`, `{xmax}`, `{duree}`, `{date}` (AAAAMMJJ) et `{aamm}` (ex. 2611). La balise `{duree}` est calculée à partir des bornes X entières, bornes incluses. L'extension est ajoutée automatiquement ; les caractères incompatibles avec un nom de fichier et les séparateurs de chemin sont supprimés ; les doublons sont rendus uniques ; tout écrasement d'un fichier existant demande confirmation.
- **Réinitialisation** : un bouton permet de restaurer les paramètres par défaut et d'effacer les réglages mémorisés.
- Interface en français ou en anglais selon la langue de QGIS. Certains réglages d'affichage et d'export sont mémorisés entre les utilisations.

**Limite actuelle :** le mode de rattachement spatial et le mode lot classique ne sont pas cumulables.

### Installation

1. Téléchargez `qgis_plugin_graphique.zip` depuis la page [Releases](https://github.com/shenri52/qgis_plugin_graphique/releases).
2. Dans QGIS, ouvrez **Extensions → Installer/Gérer les extensions → Installer depuis un ZIP**.
3. Sélectionnez l'archive téléchargée.

La version déclarée dans les métadonnées est compatible avec QGIS **3.28 à 3.99**. L'extension utilise **matplotlib**, fourni avec QGIS sous Windows et macOS. Sous Linux, installez le paquet `python3-matplotlib` s'il manque.

### Développement et vérifications

Depuis la racine du dépôt :

```bash
pip install -r requirements-dev.txt
python -m compileall -q qgis_plugin_graphique
bandit -r qgis_plugin_graphique -ll
```

**État des tests :** le répertoire `test/` et les anciens scripts `test/qt_smoke.py` et `test/qgis_stubs.py` ne sont plus présents dans la branche actuelle. Il n'y a donc pas, à ce jour, de suite de tests automatisés versionnée à lancer avec pytest, ni de smoke test Qt fourni par le dépôt. La compilation Python et Bandit ci-dessus sont des contrôles statiques ; ils ne remplacent pas un essai fonctionnel dans QGIS. Avant publication, vérifiez notamment l'ouverture de la fenêtre, les filtres, les différents types de graphiques, le rattachement spatial et chaque format d'export dans une installation QGIS réelle.

Le fichier `requirements-dev.txt` conserve des outils de développement, dont pytest et PyQt6 ; leur présence ne signifie pas que des tests ou un script Qt smoke sont actuellement fournis dans le dépôt.

### Publication d'une version

Mettez à jour `version` et `changelog` dans `qgis_plugin_graphique/metadata.txt`, puis publiez une GitHub Release dont le tag correspond à la version (par exemple `1.2.0` ou `v1.2.0`). Le workflow **Build QGIS Plugin ZIP**, déclenché à la publication d'une release, crée `qgis_plugin_graphique.zip` à partir du dossier du plugin et l'ajoute aux fichiers de la release.

### Historique des versions

- **1.1.7** – Ajout d'un bouton pour réinitialiser tous les paramètres du plugin à leurs valeurs par défaut.
- **1.1.6** – Aperçu des graphiques rendu en 200 DPI pour une meilleure netteté, sans modifier les paramètres d'export.
- **1.1.5** – Le rattachement spatial suit le prédicat QGIS `intersects`, y compris les contacts de frontière lorsqu'aucun recouvrement de surface ou de longueur positif n'existe.
- **1.1.4** – Les bornes X min/max sont appliquées à chaque lot même en présence de valeurs X non numériques ; ces valeurs sont exclues de l'axe numérique borné.
- **1.1.3** – Export CSV HORS_ZONE en UTF-8 sans BOM et séparateur virgule ; actualisation de l'aperçu lors du changement de valeur ; rattachement des lignes et polygones par mesure d'intersection maximale avec départage par FID.
- **1.1.2** – Traduction anglaise complète des nouveaux libellés et messages de détection des bornes X.
- **1.1.1** – Détection des bornes X à partir des valeurs numériques après filtre et sélection pour faciliter le calcul de `{duree}`.
- **1.1.0** – Rattachement spatial générique à une couche polygonale, graphique `HORS_ZONE`, export CSV de contrôle, constructeur d'expression, couleurs par série et aperçu du nom de fichier.
- **1.0.0** – Première version.

## English

**Graphique Couche** (Layer Chart) is a QGIS plugin that turns the attribute data of **any vector layer** into charts, with a preview before export. It is available from **Plugins → Layer Chart** and from a toolbar icon.

The plugin generalizes a drainage-monitoring script (charts per EPCI territory and for the whole department); it is no longer tied to a particular layer or field names.

A step-by-step **[user guide](GUIDE_UTILISATEUR.md)** is available in French and covers chart creation, spatial assignment and exports.

### Features

- **Data selection**: choose the layer, one or more X fields and a Y field. The first X field in the list is the axis; subsequent fields define the series. Drag fields to change their order.
- **X-axis sorting**: ascending, descending, layer order or descending Y value.
- **Y calculation**: sum, mean, median, minimum, maximum, count or no aggregation (one value per feature). If no Y field is selected, features are counted.
- **Chart types**: bar, horizontal bar, stacked bar, line, area, scatter, pie and a distribution histogram of a Y field.
- **Customization**: title, X and Y axis labels, axis min/max bounds (automatic when left blank), main and individual series colours, legend, grid, value labels, X-label rotation, integer Y ticks and histogram bin count.
- **X-range detection**: a dedicated button calculates numeric bounds from the data retained after filtering and selection. For a numeric X axis, values outside the entered bounds are excluded from the chart.
- **Filtering**: QGIS expression filter with expression builder and a “selected features only” option.
- **Preview**: display the chart in the dialog before export; in batch or spatial mode, choose which value to preview.
- **Export**: PNG, JPEG, SVG, PDF or TIFF, to a folder of your choice, with adjustable resolution and dimensions.
- **Batch mode**: one chart per distinct value of a field, with an optional global chart and a list of values to skip.
- **Optional spatial assignment** to a polygon layer, without creating or changing a field in the source layer:
  - polygon sources are assigned by maximum intersection area;
  - line sources are assigned by maximum intersection length;
  - point sources use their representative point;
  - ties in the intersection measure are resolved using the lowest QGIS feature ID (FID);
  - boundary-only contacts are also considered when no positive-area or positive-length overlap exists; the lowest FID breaks ties in that case;
  - geometries are transformed when the source and polygon layers use different coordinate reference systems (CRSs).
- Unmatched features are excluded from territorial totals. They can be shown in a separate **HORS_ZONE** chart and exported to an audit CSV containing the source feature ID and the reason for the unmatched result.
- **Custom file naming** with tags: `{couche}` (layer), `{x}`, `{y}`, `{type}`, `{agregation}` (aggregation), `{valeur}` (batch value), `{xmin}`, `{xmax}`, `{duree}` (inclusive count of integer X values between the bounds), `{date}` (YYYYMMDD) and `{aamm}` (e.g. 2611). The extension is added automatically; filename-incompatible characters and path separators are removed; duplicate names are made unique; existing files are overwritten only after confirmation.
- **Reset**: a button restores the default settings and clears the saved plugin settings.
- French or English interface according to the QGIS language. Some display and export settings are remembered between sessions.

**Current limitation:** spatial assignment and the regular batch mode cannot be used together.

### Installation

1. Download `qgis_plugin_graphique.zip` from the [Releases](https://github.com/shenri52/qgis_plugin_graphique/releases) page.
2. In QGIS, open **Plugins → Manage and Install Plugins → Install from ZIP**.
3. Select the downloaded archive.

The plugin metadata declares compatibility with QGIS **3.28 to 3.99**. It relies on **matplotlib**, bundled with QGIS on Windows and macOS. On Linux, install `python3-matplotlib` if it is missing.

### Development and checks

From the repository root:

```bash
pip install -r requirements-dev.txt
python -m compileall -q qgis_plugin_graphique
bandit -r qgis_plugin_graphique -ll
```

**Test status:** the `test/` directory and the former `test/qt_smoke.py` and `test/qgis_stubs.py` scripts are no longer present on the current branch. Therefore, the repository currently provides no versioned automated test suite to run with pytest and no Qt smoke-test script. The Python compilation and Bandit commands above are static checks; they do not replace functional testing in QGIS. Before publishing, test the dialog, filters, chart types, spatial assignment and each export format in a real QGIS installation.

The `requirements-dev.txt` file still includes development tools such as pytest and PyQt6; their presence does not mean that tests or a Qt smoke-test script are currently included in the repository.

### Releasing a version

Update `version` and `changelog` in `qgis_plugin_graphique/metadata.txt`, then publish a GitHub Release whose tag matches the plugin version (for example, `1.2.0` or `v1.2.0`). The **Build QGIS Plugin ZIP** workflow runs when a release is published, creates `qgis_plugin_graphique.zip` from the plugin directory and attaches it to the release.

### Version history

- **1.1.7** – Added a button to reset all plugin settings to their defaults.
- **1.1.6** – Chart preview rendered at 200 DPI for improved sharpness; export settings remain unchanged.
- **1.1.5** – Spatial assignment follows QGIS `intersects`, including boundary-only contacts when no positive-area or positive-length overlap exists.
- **1.1.4** – X min/max bounds are applied to every batch even when some X values are non-numeric; those values are excluded from the bounded numeric axis.
- **1.1.3** – HORS_ZONE CSV uses UTF-8 without BOM and a comma delimiter; preview refreshes when the selected value changes; line and polygon assignment use maximum intersection measure with FID tie-break.
- **1.1.2** – Complete English translations for the new X range detection labels and messages.
- **1.1.1** – Detect X min/max from numeric values after filtering and selection to support the `{duree}` tag.
- **1.1.0** – Generic spatial assignment to a polygon layer, `HORS_ZONE` chart, audit CSV export, expression builder, per-series colours and filename preview.
- **1.0.0** – Initial release.

## License

GPL-2.0. See [LICENSE](qgis_plugin_graphique/LICENSE).

## Project links

- Source code: <https://github.com/shenri52/qgis_plugin_graphique>
- Issue tracker: <https://github.com/shenri52/qgis_plugin_graphique/issues>
- Releases: <https://github.com/shenri52/qgis_plugin_graphique/releases>
