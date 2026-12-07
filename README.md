# roomie-deployment

Kustomize manifests for [Roomie](https://roomie.jannekeipert.de) on the k3s cluster, synced by
ArgoCD (registered in `cluster-deployment`, see `argocd/main-app.yaml`).

- `base/`: backend (Spring Boot), frontend (nginx-unprivileged), Postgres 18 StatefulSet,
  security headers middleware.
- `overlays/main/`: namespace `roomie`, the Ingress for roomie.jannekeipert.de, sealed secrets
  and the image pins that CI in roomie-backend / roomie-frontend rewrites on every push to main.

Secrets are Sealed Secrets only. The backend sends metrics (Micrometer OTLP) and traces
(OpenTelemetry agent) to the in-cluster Grafana Alloy receiver; nothing here holds a Grafana
Cloud credential.
