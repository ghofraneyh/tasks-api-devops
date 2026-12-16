# Tasks API : projet DevOps

![CI/CD](https://github.com/ghofraneyh/tasks-api-devops/actions/workflows/ci-cd.yml/badge.svg)

API REST de gestion de tâches (Python / Flask), avec tests, pipeline CI/CD, conteneurisation, Kubernetes, observabilité et scans de sécurité.

## Architecture

```mermaid
flowchart LR
    Dev[Développeur] --> GH[GitHub : Pull Request]
    GH --> T[Tests + Bandit]
    T --> B[Build et push de l'image]
    B --> DH[Docker Hub]
    DH --> K[Cluster kind]
    K --> Z[Scan OWASP ZAP]
```

## Prérequis

- Git, Python 3.12, Docker Desktop
- kind et kubectl

## Lancer en local (Windows)

```powershell
git clone https://github.com/ghofraneyh/tasks-api-devops.git
cd tasks-api-devops
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Sous Linux ou Mac, activez l'environnement avec `source venv/bin/activate`.

L'API est disponible sur http://localhost:5000.

## Tests

```powershell
pytest -v
```

## Docker

```powershell
docker build -t tasks-api:local .
docker run -p 5000:5000 tasks-api:local
```

Image publiée :

```powershell
docker pull ghofraneyahya/tasks-api:latest
```

## Docker Compose (API, Prometheus, Grafana)

```powershell
docker compose up --build -d
docker compose ps
docker compose down
```

| Service | URL |
|---|---|
| API | http://localhost:5000 |
| Prometheus | http://localhost:9090 |
| Grafana (admin / admin, usage local) | http://localhost:3001 |

## Kubernetes (kind)

```powershell
kind create cluster --name devops
kubectl apply -f k8s/
kubectl rollout status deployment/tasks-api --timeout=180s
kubectl get pods
kubectl port-forward svc/tasks-api 9500:80
```

Dans un deuxième terminal :

```powershell
curl.exe http://localhost:9500/health
```

Le déploiement comprend 2 replicas, des sondes readiness et liveness, et des limites de ressources.

## API

| Méthode | Route | Description | Codes |
|---|---|---|---|
| GET | `/health` | État du service | 200 |
| GET | `/tasks` | Liste des tâches | 200 |
| POST | `/tasks` | Créer une tâche | 201, 400 |
| GET | `/tasks/<id>` | Lire une tâche | 200, 404 |
| DELETE | `/tasks/<id>` | Supprimer une tâche | 204, 404 |
| GET | `/metrics` | Métriques Prometheus | 200 |

### Exemples (PowerShell, API sur le port 5000)

```powershell
Invoke-RestMethod -Method Post -Uri http://localhost:5000/tasks -ContentType "application/json" -Body '{"title":"Apprendre Docker"}'
curl.exe http://localhost:5000/tasks
curl.exe http://localhost:5000/tasks/1
curl.exe -X DELETE http://localhost:5000/tasks/1
```

### Exemple (Linux / Mac)

```bash
curl -X POST http://localhost:5000/tasks -H "Content-Type: application/json" -d '{"title":"Apprendre Docker"}'
```

Réponse :

```json
{"done": false, "id": 1, "title": "Apprendre Docker"}
```

## Observabilité

- **Métriques** : `http_requests_total` et `http_request_duration_seconds` sur `/metrics`. Le dashboard Grafana se trouve dans `grafana-dashboard.json` (Dashboards, New, Import), après ajout de la source Prometheus `http://prometheus:9090`.
- **Logs** : une ligne JSON par requête (méthode, chemin, statut, durée, `trace_id`).
- **Traces** : spans OpenTelemetry affichés en console. L'en-tête `X-Trace-Id` permet de relier réponse, log et span.

```powershell
docker compose logs api --tail 20
kubectl logs deployment/tasks-api --tail 20
```

## CI/CD et sécurité

Le workflow `.github/workflows/ci-cd.yml` contient trois jobs :

1. `test-and-sast` : tests pytest et analyse statique Bandit (échec si gravité élevée).
2. `build-and-push` (branche `main`) : publication de l'image sur Docker Hub.
3. `deploy-and-dast` : déploiement sur un cluster kind temporaire, test de `/health`, puis scan OWASP ZAP baseline.

Les rapports `sast-report` et `zap-report` sont téléchargeables dans les artifacts de chaque run sur `main`. Le scan ZAP est informatif : ses alertes ne bloquent pas le pipeline.

Secrets GitHub nécessaires : `DOCKERHUB_USERNAME` et `DOCKERHUB_TOKEN`.

## Limites connues

- Les tâches sont gardées en mémoire : elles disparaissent au redémarrage et chaque pod a sa propre liste.
- Pas d'authentification.
- Améliorations possibles : base de données, export des traces vers Jaeger.