# PrediMBDS

API web de prédiction (FastAPI) qui expose un modèle de régression logistique
entraîné sur le jeu de données Iris. Projet fil rouge du cours DevOps du
Master 2 MBDS (ESATIC), état à la fin de la séance 2.

## Points d'accès

| Méthode | Chemin     | Rôle                                         |
|---------|------------|----------------------------------------------|
| GET     | `/health`  | Contrôle de santé                            |
| POST    | `/predict` | Prédiction de la classe d'une fleur d'iris   |
| GET     | `/metrics` | Métriques Prometheus (expliquées au ch. 6)   |

## Installation (Python 3.12)

```bash
git clone https://github.com/OpakOfficiel/predimbds.git
cd predimbds
python -m venv .venv && source .venv/bin/activate   # Windows : .venv\Scripts\activate
pip install -r requirements.txt -r requirements-dev.txt
```

## Entraîner le modèle, vérifier, tester

```bash
python train.py          # crée model/model.joblib (non versionné : artefact reconstruit)
ruff check .             # analyse statique
python -m pytest -q      # tests automatisés
```

## Lancer l'API

```bash
uvicorn app.main:app --reload
curl -X POST http://127.0.0.1:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"sepal_length": 5.1, "sepal_width": 3.5, "petal_length": 1.4, "petal_width": 0.2}'
# → {"classe":"setosa","version":"dev"}
```

## Règles de contribution

- La branche `main` est protégée : toute modification passe par une pull request.
- Branches courtes nommées `type/description` (ex. `feat/version-endpoint`).
- Messages de commit au format [Conventional Commits](https://www.conventionalcommits.org/fr/)
  (`feat:`, `fix:`, `docs:`, `test:`, `chore:`…) ; versions selon SemVer.
- Contrôles locaux facultatifs : `pip install pre-commit && pre-commit install`
  (ruff, ruff-format, gitleaks).
