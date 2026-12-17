# Iris MLOps – Déploiement automatisé sur Azure

TP intégrateur « Déploiement des systèmes intelligents » : CI/CD – MLOps – Monitoring.

Classification des fleurs Iris (scikit-learn) exposée par une API FastAPI, entraînée et
suivie avec MLflow, validée par Ruff / Black / Pytest / SonarQube / JMeter, déployée
automatiquement sur Azure App Service par GitHub Actions et surveillée avec
Prometheus + Grafana.

## Structure

```
iris-mlops/
├── .github/workflows/ci-cd.yml   # pipeline quality → tests → sonarqube → training → performance → deploy
├── app/
│   ├── main.py                   # API FastAPI (/, /health, /predict, /metrics, /docs)
│   └── train.py                  # entraînement + suivi MLflow + sélection du meilleur modèle
├── tests/test_api.py             # tests Pytest (modèle simulé avec patch)
├── performance/
│   ├── test.jmx                  # plan JMeter : 20 users, ramp-up 5 s, 10 boucles
│   └── check_results.py          # validation : erreurs ≤ 1 %, P95 ≤ 500 ms
├── monitoring/
│   ├── docker-compose.yml        # Prometheus (9090) + Grafana (3000)
│   └── prometheus.yml            # scrape de l'App Service Azure
├── requirements.txt / requirements-dev.txt
├── sonar-project.properties
└── pyproject.toml                # configuration Ruff / Black
```

## Exécution locale

```powershell
py -3.11 -m venv .venv
.venv\Scripts\activate
pip install -r requirements-dev.txt

python -m app.train                                   # entraîne et crée model.joblib
mlflow ui --backend-store-uri sqlite:///mlflow.db --port 5000

uvicorn app.main:app --port 8000                      # http://localhost:8000/docs

ruff check . ; black --check .
python -m pytest -v --cov=app.main --cov-report=xml --junitxml=pytest-report.xml

jmeter -n -t performance/test.jmx -l results.jtl -e -o jmeter-report
python performance/check_results.py
```

## Configuration GitHub (Settings > Secrets and variables > Actions)

| Type     | Nom                     | Valeur                                   |
|----------|-------------------------|------------------------------------------|
| Secret   | `SONAR_TOKEN`           | jeton SonarQube / SonarQube Cloud        |
| Secret   | `SONAR_HOST_URL`        | URL du serveur SonarQube                 |
| Secret   | `AZURE_CLIENT_ID`       | identité fédérée (OIDC)                  |
| Secret   | `AZURE_TENANT_ID`       | tenant Microsoft Entra                   |
| Secret   | `AZURE_SUBSCRIPTION_ID` | abonnement Azure for Students            |
| Variable | `AZURE_WEBAPP_NAME`     | nom de l'App Service                     |
| Variable | `AZURE_WEBAPP_URL`      | `https://<app>.azurewebsites.net` (sans `/` final) |

## Azure App Service

- Runtime Python 3.11, Linux, plan F1.
- Commande de démarrage : `python -m uvicorn app.main:app --host 0.0.0.0 --port 8000`
- Variable d'application : `SCM_DO_BUILD_DURING_DEPLOYMENT=true`

## Monitoring

Remplacer `VOTRE-HOTE-AZURE.azurewebsites.net` dans `monitoring/prometheus.yml`, puis :

```powershell
cd monitoring
docker compose up -d
```

Prometheus : http://localhost:9090 — Grafana : http://localhost:3000 (admin / admin),
source de données `http://prometheus:9090`.

### Requêtes PromQL

| Indicateur | Requête |
|---|---|
| Disponibilité | `up{job="iris-api-azure"}` |
| Prédictions | `sum(iris_predictions_total)` |
| Par classe | `sum by (classe) (iris_predictions_total)` |
| Prédictions / s | `sum(rate(iris_predictions_total[5m]))` |
| Latence moyenne | `sum(rate(http_request_duration_seconds_sum{handler="/predict"}[5m])) / sum(rate(http_request_duration_seconds_count{handler="/predict"}[5m]))` |
| P95 | `histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket{handler="/predict"}[5m])))` |
| Taux d'erreur 5xx (%) | `100 * sum(rate(http_requests_total{handler="/predict",status=~"5.."}[5m])) / sum(rate(http_requests_total{handler="/predict"}[5m]))` |
| Mémoire | `process_resident_memory_bytes{job="iris-api-azure"}` |

Alertes : `up == 0` pendant 1 min ; P95 > 0,5 s pendant 2 min ; erreurs > 5 % pendant 2 min.
