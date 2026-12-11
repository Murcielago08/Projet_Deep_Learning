# Prévision J+1 de la consommation électrique française

Projet fil rouge du module Deep Learning (Ynov, M2 Data). L'objectif est de prévoir la consommation nationale des 24 prochaines heures. On compare des baselines (naïves, SARIMAX) à au moins trois réseaux (MLP fenêtré, LSTM/GRU, CNN-1D), on suit les expériences dans MLflow, et on déploie sur Hugging Face par CI/CD.

> Les sections ci-dessous seront complétées au fil des jalons.

## Lancer le projet en 3 commandes

```bash
python -m venv .venv && source .venv/bin/activate   # sous Windows : .venv\Scripts\activate
pip install -e .
jupyter lab notebooks/
```

## Résultats (protocole commun : 12 plis walk-forward sur 2024, horizon 24 h)

| Modèle | MAE (MW) | MAPE (%) |
|---|---|---|
| Naïve J-1 | à compléter | à compléter |
| Naïve J-7 | à compléter | à compléter |
| SARIMAX | à compléter | à compléter |
| MLP fenêtré | à compléter | à compléter |
| LSTM / GRU | à compléter | à compléter |
| CNN-1D | à compléter | à compléter |

## Service en ligne

- Badge du workflow : à ajouter
- URL du Space Hugging Face : à ajouter

## Structure du dépôt

```text
├── data/                    conso_france_horaire.csv (113 976 h, 2012-2024)
├── docs/formulation.md      formulation du problème
├── docs/cours/              supports de cours
├── notebooks/               exploration, baselines, réseaux, comparaison
├── src/                     données, features, modèles, entraînement, export
├── api/                     /health et /predict
├── models/                  modèle ONNX et métadonnées
├── tests/                   inférence connue, équivalence ONNX, entrée mal formée
└── .github/workflows/       CI/CD : tests, export, publication sur le Hub
```
