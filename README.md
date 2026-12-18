# MLOps Lab — Churn Prediction Pipeline

Pipeline MLOps complet pour la prédiction de churn client : génération et préparation des données, entraînement et validation par seuil F1, registre local avec rollback, API FastAPI conteneurisée, détection de dérive, suivi DVC et CI/CD GitHub Actions (GitFlow).

## Structure du projet

```text
mlops-lab-01/
├── .github/workflows/
│   └── mlops-ci-cd.yml        # Pipeline CI/CD GitHub Actions adapté à GitFlow
├── data/                      # Données brutes, prétraitées et splits (gérés par DVC)
├── logs/                      # Journaux d'inférence JSON (predictions.log)
├── models/                    # Modèles versionnés .joblib et alias actif model.joblib
├── registry/                  # Métadonnées candidat, modèle actif et statistiques d'entraînement
├── reports/                   # Rapport d'évaluation sur test (metrics.json)
├── src/
│   ├── generate_data.py       # Étape 1 : génération du dataset synthétique data/raw.csv
│   ├── prepare_data.py        # Étape 2 : nettoyage, contrôles qualité et data/processed.csv
│   ├── pipeline_utils.py      # Constantes, chemins et utilitaires JSON/SHA-256 partagés
│   ├── train.py               # Étape 3 : split, entraînement et tuning du seuil sur validation
│   ├── evaluate.py            # Étape 4 : évaluation sur test et génération de reports/metrics.json
│   ├── register.py            # Étape 5 : gate F1, versionnement et promotion dans registry/
│   ├── api.py                 # Étape 6 : API FastAPI (/health, /predict) et logs JSON
│   ├── monitor_drift.py       # Étape 7 : détection de dérive (score Z) via logs/predictions.log
│   └── rollback.py            # Étape 8 : restauration d'une version précédente du modèle
├── Dockerfile                 # Image Docker Python 3.11 pour l'API FastAPI
├── docker-compose.yml         # Orchestration locale avec volume ./logs:/app/logs
├── dvc.yaml                   # Définition du pipeline reproductible DVC
├── dvc.lock                   # Empreintes MD5 verrouillées des entrées et sorties DVC
├── requirements.txt           # Dépendances Python figées pour reproductibilité pip
└── training_gate.txt          # Seuil de gate F1 utilisé pour le suivi de configuration
```

## Installation et reproductibilité (`requirements.txt`)

Créer puis activer l'environnement virtuel Python 3.11 et installer les dépendances exactes figées dans `requirements.txt` :

```powershell
python -m venv venv_mlops
.\venv_mlops\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Installer `dvc` séparément dans l'environnement local si vous exécutez le pipeline DVC en local (`pip install dvc`).

## Étapes du pipeline et commandes

### 1. Pipeline reproductible avec DVC

Le fichier `dvc.yaml` enchaîne quatre étapes (`generate` → `prepare` → `train` → `evaluate`) et verrouille les empreintes dans `dvc.lock` :

```powershell
dvc dag       # Afficher le graphe de dépendances du pipeline
dvc status    # Vérifier si des dépendances de code ou de données ont changé
dvc repro     # Reproduire uniquement les étapes modifiées et leurs dépendantes
```

### 2. Exécution manuelle étape par étape

1. **Génération des données (`src/generate_data.py`)** — crée `data/raw.csv` (1200 lignes, `seed=42`).
2. **Prétraitement et quality checks (`src/prepare_data.py`)** — nettoie les valeurs aberrantes, valide le schéma et écrit `data/processed.csv` + `registry/train_stats.json`.
3. **Entraînement (`src/train.py`)** — découpe `train` (60 %), `validation` (15 %), `test` (25 %), entraîne la régression logistique, sélectionne le meilleur seuil sur `validation` et sauvegarde `models/candidate.joblib` + `registry/candidate.json`.
4. **Évaluation (`src/evaluate.py`)** — évalue `models/candidate.joblib` sur `data/splits/test.csv` et enregistre `reports/metrics.json`.
5. **Enregistrement et Quality Gate (`src/register.py`)** — vérifie que `f1 >= gate_f1` et `f1 > baseline_f1`, copie le modèle versionné dans `models/` et met à jour `models/model.joblib`, `registry/current_model.txt` et `registry/current_model.json`.

```powershell
python src/generate_data.py
python src/prepare_data.py
python src/train.py --version v1
python src/evaluate.py
python src/register.py --gate-f1 0.70
```

### 3. Exposition API, monitoring du drift et rollback

Démarrer le service FastAPI en local :

```powershell
uvicorn src.api:app --reload
```

Endpoints disponibles :
- `GET http://127.0.0.1:8000/health` — vérifie l'état du service et le modèle actif lu depuis `registry/current_model.txt`.
- `POST http://127.0.0.1:8000/predict` — calcule la prédiction et la probabilité de churn puis écrit une ligne JSON dans `logs/predictions.log`.

Surveiller la dérive des variables en production par score Z et revenir en arrière si nécessaire :

```powershell
python src/monitor_drift.py
python src/rollback.py
```

## Conteneurisation Docker et Docker Compose

Assurez-vous d'avoir un modèle actif promu dans `models/` et `registry/current_model.txt` avant de construire l'image :

```powershell
docker build -t churn-api:latest .
docker run -d --name churn-api-demo -p 8000:8000 churn-api:latest
```

Ou via Docker Compose (monte `./logs:/app/logs` pour conserver les logs sur l'hôte) :

```powershell
docker compose up -d
docker compose logs -f churn-api
docker compose down
```

## Configuration des variables et secrets GitHub Actions

Le workflow `.github/workflows/mlops-ci-cd.yml` utilise des variables de dépôt (`vars.*`) et un environnement `staging` qu'un nouveau contributeur doit configurer sur GitHub avant d'exécuter la CI/CD.

Dans le dépôt GitHub, ouvrir **Settings → Secrets and variables → Actions** :

### Variables de dépôt (onglet **Variables**)

| Nom | Valeur recommandée | Rôle dans `.github/workflows/mlops-ci-cd.yml` |
| --- | --- | --- |
| `PY_VERSION` | `3.11` | Version Python utilisée par `actions/setup-python@v5` dans `ci` et `ml_validation` |
| `F1_GATE_THRESHOLD` | `0.70` | Seuil minimal de F1-score vérifié par l'étape *Vérifier le Quality Gate* dans `ml_validation` |
| `APP_ENV` | `staging` | Nom d'environnement affiché lors de l'étape *Simulation du déploiement* du job `cd` |

Ces paramètres (`PY_VERSION`, `F1_GATE_THRESHOLD`, `APP_ENV`) sont des paramètres de configuration non sensibles : ils doivent être créés comme **Repository variables** (visibles dans les logs) et non comme secrets.

### Secrets de dépôt (onglet **Secrets**)

Toute information sensible (clé SSH de déploiement, jeton d'API, mot de passe ou `DEMO_SECRET` pour les tests) doit être ajoutée dans l'onglet **Repository secrets** afin d'être chiffrée et automatiquement masquée dans les logs GitHub Actions (`${{ secrets.NOM_DU_SECRET }}`).

### Environnement de déploiement

Dans **Settings → Environments**, créer un environnement nommé `staging` (utilisé par `environment: staging` dans le job `cd` sur `main`). Pour ajouter une validation humaine avant la livraison, activer **Required reviewers** sur cet environnement.
