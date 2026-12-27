# 📈 Analyse des données boursières de Mastercard (MA)

Centralisation et visualisation de l’historique boursier de Mastercard Incorporated (NYSE : MA), du 25 mai 2006 au 18 mars 2025.

**Auteur : HIBA ROUCHDI**

## Sommaire

- [Objectifs](#objectifs)
- [Structure du dépôt](#structure-du-dépôt)
- [Données](#données)
- [Utilisation](#utilisation)
- [Figures produites](#figures-produites)
- [Principaux résultats](#principaux-résultats)
- [Limites](#limites)

## Objectifs

1. Regrouper cinq fichiers CSV dans un classeur Excel unique.
2. Présenter l’évolution du cours, des dividendes, du volume et du risque sous forme de figures.

## Structure du dépôt

```
.
├── README.md
├── Mastercard_stock_history.csv
├── Mastercard_stock_dividends.csv
├── Mastercard_stock_spilts.csv
├── Mastercard_stock_action.csv
├── Mastercard_stock_info.csv
├── Mastercard_donnees_centralisees.xlsx
└── Mastercard_figures_HIBA_ROUCHDI.ipynb
```

## Données

### Fichiers sources

| Fichier | Contenu |
|---|---|
| `Mastercard_stock_history.csv` | Cours quotidiens, volume, dividendes et fractionnements |
| `Mastercard_stock_dividends.csv` | Dates et montants des dividendes |
| `Mastercard_stock_spilts.csv` | Fractionnement d’actions (le nom « spilts » est celui d’origine) |
| `Mastercard_stock_action.csv` | Dividendes et fractionnements réunis |
| `Mastercard_stock_info.csv` | Informations sur la société à la date d’extraction |

### Classeur centralisé

| Onglet | Contenu |
|---|---|
| `Sommaire` | Description des onglets |
| `Données` | Table principale, une ligne par séance |
| `Événements` | 74 dividendes et 1 fractionnement |
| `Synthèse annuelle` | Indicateurs par année, calculés par formules |
| `Entreprise` | Informations sur la société, par catégorie |
| `Dirigeants` | Équipe de direction |

### Colonnes de l’onglet `Données`

| Colonne | Description |
|---|---|
| `Date` | Date de la séance |
| `Année` | Année extraite de la date |
| `Ouverture (USD)` | Cours d’ouverture |
| `Plus haut (USD)` | Cours le plus élevé de la séance |
| `Plus bas (USD)` | Cours le plus bas de la séance |
| `Clôture (USD)` | Cours de clôture |
| `Volume` | Nombre d’actions échangées |
| `Dividende (USD)` | Dividende par action (0 si aucun) |
| `Fractionnement (ratio)` | Ratio du fractionnement (0 si aucun) |
| `Événement` | Type d’événement, le cas échéant |

## Utilisation

### Avec Google Colab (recommandé)

1. Ouvrir [Google Colab](https://colab.research.google.com).
2. Importer `Mastercard_figures_HIBA_ROUCHDI.ipynb`.
3. Cliquer sur **Exécution → Tout exécuter**.
4. Envoyer `Mastercard_donnees_centralisees.xlsx` quand le notebook le demande.

### En local

```bash
pip install pandas matplotlib openpyxl jupyter
jupyter notebook Mastercard_figures_HIBA_ROUCHDI.ipynb
```

Placer le classeur Excel dans le même dossier que le notebook.

## Figures produites

Les images sont enregistrées dans le dossier `figures/`, puis compressées dans `figures_HIBA_ROUCHDI.zip`.

| Fichier | Figure |
|---|---|
| `01_cours.png` | Cours de clôture et moyennes mobiles (50 et 200 séances) |
| `02_variation_annuelle.png` | Variation du cours par année |
| `03_dividendes.png` | Dividendes cumulés par année |
| `04_volume.png` | Volume moyen par séance |
| `05_drawdown.png` | Baisse depuis le sommet précédent |
| `06_rendements.png` | Distribution des rendements quotidiens |

## Principaux résultats

- La baisse maximale depuis un sommet atteint environ **63 %**.
- Le dividende annuel passe de **0,06 USD** en 2008 à **2,64 USD** en 2024.
- La plus forte baisse annuelle est celle de 2008 (environ **-33 %**).

## Limites

- Les années 2006 et 2025 sont incomplètes.
- Les anciens cours semblent ajustés, au moins pour le fractionnement 10 pour 1 de 2014.
- La dernière séance semble avoir été extraite avant la clôture.
- Les informations sur la société datent de mars 2025.
- Ce projet est une analyse descriptive et ne constitue pas un conseil en investissement.
