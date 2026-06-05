**Weather App (Kubernetes manifests)**

This repository contains Kubernetes manifests for a small weather application composed of three services and a managed MySQL (MariaDB) backing store. The manifests are organized by component to make deployment and maintenance straightforward.

**Architecture**
- **UI**: Frontend web app serving the user interface.
- **Auth**: Authentication service providing user login and DB-backed credentials.
- **Weather**: Backend service that fetches/processes weather data.
- **MySQL (MariaDB)**: Stateful persistent database for the Auth service.

**Components & where to find them**
- **UI manifests**: [ui/deployment.yaml](ui/deployment.yaml), [ui/service.yaml](ui/service.yaml), [ui/ingress.yaml](ui/ingress.yaml)
- **Auth manifests**: [auth/deployment.yaml](auth/deployment.yaml), [auth/service.yaml](auth/service.yaml)
- **Weather manifests**: [weather/deployment.yaml](weather/deployment.yaml), [weather/service.yaml](weather/service.yaml)
- **MySQL (stateful)**: [auth/mysql/statefulset.yaml](auth/mysql/statefulset.yaml), [auth/mysql/headless-service.yaml](auth/mysql/headless-service.yaml), [auth/mysql/init-job.yaml](auth/mysql/init-job.yaml)
- **Top-level deployment**: [deployment.yaml](deployment.yaml)

**Quick deployment (cluster)**
1. Ensure you have a Kubernetes cluster and `kubectl` configured.
2. Create the secrets referenced by the manifests (example):

```bash
kubectl create secret generic mysql-secret \
  --from-literal=root-password='ROOT_PASS' \
  --from-literal=auth-password='AUTH_PASS' \
  --from-literal=secret-key='APP_SECRET'
```

3. Apply manifests (order matters for stateful DB initialization):

```bash
kubectl apply -f auth/mysql/statefulset.yaml
kubectl apply -f auth/mysql/headless-service.yaml
kubectl apply -f auth/mysql/init-job.yaml
kubectl apply -f auth/service.yaml
kubectl apply -f auth/deployment.yaml
kubectl apply -f weather/service.yaml
kubectl apply -f weather/deployment.yaml
kubectl apply -f ui/service.yaml
kubectl apply -f ui/deployment.yaml
kubectl apply -f ui/ingress.yaml
```

Note: You may prefer grouping files into a single directory and applying with `kubectl apply -k` or a Helm chart for production use.

**Configuration & environment variables**
- Auth service expects DB settings and a secret key via environment variables (`DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_PORT`, `SECRET_KEY`). See [auth/deployment.yaml](auth/deployment.yaml).
- UI expects `AUTH_HOST`, `AUTH_PORT`, `WEATHER_HOST`, and `WEATHER_PORT`. See [ui/deployment.yaml](ui/deployment.yaml).
- Weather service reads an API key from a secret. See [weather/deployment.yaml](weather/deployment.yaml).

**Ports**
- UI: container port 3000 (service `weatherapp-ui`).
- Auth: container port 8080 (service `weatherapp-auth`).
- Weather: container port 5000 (service `weatherapp-weather`).
- MySQL: port 3306 (stateful `mysql`).

**Ingress & TLS**
- Ingress manifest is at [ui/ingress.yaml](ui/ingress.yaml). It references TLS secret `weatherapp-ui-tls` and hostnames. Verify DNS / `/etc/hosts` entries and TLS secret before enabling in a cluster.

**Known issues & notes**
- The repository contains a few mismatches you should verify before deploying:
  - `ui/ingress.yaml` backend references service `weather-ui`, while the actual UI service is `weatherapp-ui`.
  - Hosts listed under `tls` and `rules` differ (`weatherapp.local` vs `weather.local`) — update to a single hostname.
  - `weather/deployment.yaml` references a secret name `weatehr` (possible typo) for the API key — confirm or correct the secret name and key.
  - `auth/deployment.yaml` top-level `deployment.yaml` at repo root have slightly different metadata names; pick a canonical manifest when deploying.

**Local testing / port-forwarding**
You can port-forward the UI and backend locally for quick testing:

```bash
# UI -> localhost:3000
kubectl port-forward svc/weatherapp-ui 3000:3000
# Weather -> localhost:5000
kubectl port-forward svc/weatherapp-weather 5000:5000
# Auth -> localhost:8080
kubectl port-forward svc/weatherapp-auth 8080:8080
```

**Suggested next steps**
- Fix the ingress and service name mismatches in `ui/ingress.yaml`.
- Consolidate manifest naming conventions (labels and service names) for consistency.
- Consider a kustomize overlay or Helm chart for parametric deployments and secret handling.

If you want, I can:
- open a PR that fixes the ingress/service/secret name mismatches,
- add a `kustomization.yaml` or simple `README` examples to generate the secrets, or
- create a Helm chart scaffold for easier deployments.

---
Generated on 2026-06-05. If you'd like a different README style (short cheat-sheet, or full contributor guide), tell me which and I will update it.
