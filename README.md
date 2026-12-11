# Prévision J+1 de la consommation électrique française

Projet fil rouge du module Deep Learning (Ynov, M2 Data). L'objectif est de prévoir la consommation nationale des 24 prochaines heures. On compare des baselines (naïves, SARIMAX) à au moins trois réseaux (MLP fenêtré, LSTM/GRU, CNN-1D), on suit les expériences dans MLflow, et on déploie sur Hugging Face par CI/CD.

> Les sections ci-dessous seront complétées au fil des jalons.

## Sommaire

- [Lancer le projet en 3 commandes](#lancer-le-projet-en-3-commandes)
- [Installation détaillée](#installation-détaillée)
  1. [Cloner le dépôt](#1-cloner-le-dépôt)
  2. [Créer et activer l'environnement virtuel](#2-créer-et-activer-lenvironnement-virtuel)
  3. [Installer les dépendances](#3-installer-les-dépendances)
  4. [Se connecter à Hugging Face](#4-se-connecter-à-hugging-face-seulement-pour-publier-depuis-sa-machine)
  5. [Lancer les notebooks](#5-lancer-les-notebooks)
- [Résultats](#résultats-protocole-commun--12-plis-walk-forward-sur-2024-horizon-24-h)
- [Service en ligne](#service-en-ligne)
- [Structure du dépôt](#structure-du-dépôt)

## Lancer le projet en 3 commandes

Prérequis : Python **3.11 ou 3.12** (imposé par `pyproject.toml`).

**Windows (PowerShell)**
```powershell
py -3.12 -m venv .deep_learning; .deep_learning\Scripts\activate
pip install -e .
jupyter lab notebooks/
```

**Linux / macOS**
```bash
python3.12 -m venv .deep_learning && source .deep_learning/bin/activate
pip install -e .
jupyter lab notebooks/
```

> Si PowerShell refuse d'activer l'environnement (« l'exécution de scripts est désactivée »), lancez une fois `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

## Installation détaillée

### 1. Cloner le dépôt
```bash
git clone https://github.com/Murcielago08/Projet_Deep_Learning.git
cd Projet_Deep_Learning
```

### 2. Créer et activer l'environnement virtuel
```powershell
py -3.12 -m venv .deep_learning      # Windows
.deep_learning\Scripts\activate      # Windows
```
```bash
python3.12 -m venv .deep_learning      # Linux / macOS
source .deep_learning/bin/activate     # Linux / macOS
```
Le dossier `.deep_learning/` est ignoré par Git.

### 3. Installer les dépendances
```bash
python -m pip install --upgrade pip
pip install -e .
pip install huggingface_hub
```

### 4. Se connecter à Hugging Face (seulement pour publier depuis sa machine)
```bash
hf auth login      # coller un jeton « Write », répondre n à « Add token as git credential? »
hf auth whoami     # vérifie la connexion
```
- Le jeton est stocké hors du dépôt, dans `~/.cache/huggingface/`. **Il ne doit jamais être commité** : `.env` et `*.token` sont dans le `.gitignore`.
- En CI, le workflow utilise le secret GitHub `HF_TOKEN` (**Settings → Secrets and variables → Actions**).

### 5. Lancer les notebooks
```bash
jupyter lab notebooks/
```
Les notebooks lisent les données dans `data/conso_france_horaire.csv` et s'exécutent de haut en bas.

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
