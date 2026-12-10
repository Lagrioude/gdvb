# GDVB en Aveyron : écoles inscrites en 2026 et 2027

Carte interactive des écoles de l'Aveyron inscrites au **Grand Défi Vivez Bougez** (GDVB) pour les éditions 2026 et 2027.

- Boutons **2026 / 2027 / Les deux** pour choisir l'édition affichée
- Couleurs selon le suivi :
  - **vert** : école inscrite en 2026 et en 2027
  - **orange** : école nouvelle en 2027
  - **bleu** : école inscrite en 2026, pas encore réinscrite en 2027
- Survol ou clic sur un point : nom de l'école, commune, statut, code UAI
- Liste des écoles à droite, zoom à la molette ou avec les boutons

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | La carte (page autonome, sans dépendance) |
| `communes.json` | Contours simplifiés des 285 communes de l'Aveyron (fond de carte) |
| `data/ecoles_gdvb_aveyron.csv` | Tableau des 66 écoles (UAI, commune, statut, inscription 2026 / 2027, coordonnées) |
| `data/GDVB_Aveyron_2026_ecoles.geojson` | Calque des 59 écoles 2026, importable dans uMap |
| `data/GDVB_Aveyron_2027_ecoles.geojson` | Calque des 27 écoles 2027, importable dans uMap |
| `.nojekyll` | Indique à GitHub Pages de servir les fichiers tels quels |

## Publier la carte avec GitHub Pages

1. Créer un dépôt sur GitHub (par exemple `gdvb-aveyron`).
2. Déposer tous les fichiers à la racine du dépôt (bouton **Add file → Upload files**), en gardant le dossier `data`.
3. Aller dans **Settings → Pages**, choisir **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
4. Après une ou deux minutes, la carte est en ligne à l'adresse `https://<votre-identifiant>.github.io/gdvb-aveyron/`.

> La page charge `communes.json` : ouverte directement depuis l'ordinateur (double-clic), le fond des communes peut ne pas s'afficher. En ligne sur GitHub Pages, tout fonctionne.

## Mettre à jour les inscriptions 2027

Les écoles sont stockées dans `index.html`, dans la ligne qui commence par `const P=[`. Chaque école a la forme :

```
{"u":"0120190S","n":"École Arsène Ratier","c":"Bozouls","s":"Public","x":2.72369,"y":44.47021,"a":0,"b":1,"i":"12033"}
```

- `a` : 1 si inscrite en 2026, `b` : 1 si inscrite en 2027
- `x`, `y` : longitude, latitude ; `i` : code INSEE de la commune (sert à colorer la commune)

Pour ajouter une réinscription, passer `b` à `1` pour l'école concernée. Les chiffres clés en haut de la page sont écrits en dur : les mettre à jour en même temps.

## Sources

- Inscriptions : [gdvb.fr — Le GDVB en chiffres](https://www.gdvb.fr/le-gdvb-en-chiffre.html), éditions 2026 et 2027, relevé du 10/12/2026 (édition 2027 encore ouverte, du 22 février au 4 avril 2027).
- Positions des écoles, codes UAI et contours des communes : carte uMap [GDVB écoles Avey 2026](https://umap.openstreetmap.fr/fr/map/gdvb-ecoles-avey-2026_1331406).

## Points à vérifier

- 2027 : une école est déclarée « Monteils » sur la commune du Bas Ségala ; elle est placée sur l'école publique de Monteils (inscrite en 2026). Il peut aussi s'agir de La Bastide-l'Évêque.
- 2026 : le site compte 60 inscriptions, mais l'école Saint-Michel de Belmont-sur-Rance y figure deux fois (59 écoles distinctes).
- Écarts avec la couche uMap « GDVB 2026 » : Laissac (Charles de Gaulle) et Sainte-Croix (Célestin Rossignol) sont sur le site mais pas sur la carte uMap ; l'école publique Michel Molhérat de Laguiole est sur la carte uMap mais pas sur le site.
