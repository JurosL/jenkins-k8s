# Architecture

## Flux GitOps (cible)

```mermaid
flowchart LR
  dev[Pull Request] --> ci[GitHub Actions<br/>kubeconform + helm template]
  ci -->|merge sur main| git[(Dépôt Git<br/>helm/values.yaml)]
  helmrepo[(charts.jenkins.io<br/>chart 5.15.10)] --> argo
  git --> argo[Argo CD<br/>AppProject ci-tools]
  argo -->|sync auto, prune, selfHeal| ns
  subgraph ns[Namespace jenkins — PSA restricted]
    sts[StatefulSet jenkins<br/>+ sidecar JCasC] --> pvc[(PVC 8Gi)]
    svc[Service ClusterIP :8080] --> sts
    agent[Service jenkins-agent :50000] --> sts
    sec[Secret jenkins-admin<br/>hors Git] -.-> sts
  end
```

## Composants

| Composant | Rôle |
|---|---|
| `helm/values.yaml` | Seule configuration versionnée du contrôleur : image, ressources, secret admin, JCasC, persistance |
| Chart `jenkins/jenkins` | Génère le StatefulSet, les Services, le RBAC des agents, les ConfigMaps JCasC et le PVC |
| Sidecar `config-reload` | Recharge la configuration JCasC quand une ConfigMap change |
| `argocd/appproject.yaml` | Périmètre autorisé : 2 sources, 1 destination, création de Namespace seulement |
| `argocd/jenkins.yaml` | Application multi-source, synchronisation automatique |
| `manifests/` | Variante minimale sans Helm, à but pédagogique |
| `.github/workflows/validate.yaml` | Valide les deux variantes et les ressources Argo CD à chaque PR |

## Sécurité

- Pod Security Admission `restricted` imposée sur le namespace.
- Non-root (UID 1000), `readOnlyRootFilesystem`, `capabilities: drop ALL`, seccomp `RuntimeDefault` : valeurs par défaut du chart, reproduites dans `manifests/`.
- Aucun secret dans Git ; Service non exposé hors du cluster.
- CI avec `permissions: contents: read` et des actions épinglées par SHA.
