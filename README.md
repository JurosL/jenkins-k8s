# jenkins-k8s — Jenkins sur Kubernetes, en GitOps

[![validate](https://github.com/JurosL/jenkins-k8s/actions/workflows/validate.yaml/badge.svg)](https://github.com/JurosL/jenkins-k8s/actions/workflows/validate.yaml)

Déploiement d'un contrôleur **Jenkins** sur Kubernetes, de façon reproductible et sécurisée :
chart **Helm** officiel, configuration **as code** (JCasC), livraison **GitOps** avec **Argo CD**, validation en **CI**.

> **Objectif :** montrer qu'un outil stateful et sensible comme Jenkins peut être déployé sans action manuelle dans le cluster, avec des versions épinglées, sans secret dans Git et sous la Pod Security `restricted`.

## Structure

```
.
├── helm/values.yaml          # configuration du chart officiel jenkins/jenkins
├── argocd/
│   ├── appproject.yaml       # périmètre minimal (sources, destination)
│   └── jenkins.yaml          # Application multi-source, sync automatique
├── manifests/                # variante sans Helm (Kustomize), pédagogique
├── .github/workflows/        # validation kubeconform + helm template
└── docs/
    ├── architecture.md
    ├── decisions.md          # choix techniques (ADR)
    └── lessons-learned.md
```

## Ce qui a été corrigé par rapport à la première version

| Avant | Maintenant |
|---|---|
| `emptyDir` : données perdues à chaque redémarrage | PVC 8Gi, persistance testée en supprimant le pod |
| `lts-jdk11` (Java 11, plus pris en charge) | `2.580.3-lts-jdk21`, épinglé |
| 256Mi de mémoire, aucune sonde | 1Gi demandé / 2Gi max, heap à 75 % de la limite, startup/readiness/liveness |
| Root possible, aucun `securityContext` | Non-root, root FS en lecture seule, `drop ALL`, seccomp, PSA `restricted` |
| `NodePort` exposé | `ClusterIP`, accès par port-forward |
| Déploiement par `kubectl create` | Helm + Argo CD (prune, selfHeal), CI de validation |

## Déploiement GitOps (recommandé)

Prérequis : un cluster Kubernetes (testé sur minikube v1.39 / Kubernetes v1.37) et Argo CD (testé en v3.6.6).

```bash
# 1. Namespace + secret admin, créés HORS de Git
kubectl create namespace jenkins
kubectl label namespace jenkins pod-security.kubernetes.io/enforce=restricted
kubectl -n jenkins create secret generic jenkins-admin \
  --from-literal=jenkins-admin-user=admin \
  --from-literal=jenkins-admin-password="$(openssl rand -base64 24)"

# 2. Projet et Application Argo CD
kubectl apply -f argocd/appproject.yaml
kubectl apply -f argocd/jenkins.yaml

# 3. Suivi
kubectl -n argocd get application jenkins
kubectl -n jenkins get pods,pvc
```

Toute modification passe ensuite par une Pull Request sur `helm/values.yaml`. Argo CD l'applique, et annule toute modification faite à la main dans le cluster.

## Déploiement Helm direct

```bash
helm repo add jenkins https://charts.jenkins.io
helm upgrade --install jenkins jenkins/jenkins --version 5.15.10 \
  -n jenkins -f helm/values.yaml --wait --timeout 10m
```

## Variante sans Helm (pédagogique)

```bash
kubectl apply -k manifests/
kubectl -n jenkins rollout status deploy/jenkins
```

Mot de passe initial (cette variante ne configure pas d'admin) :

```bash
kubectl -n jenkins exec deploy/jenkins -- cat /var/jenkins_home/secrets/initialAdminPassword
```

## Accès

```bash
kubectl -n jenkins port-forward svc/jenkins 8080:8080
# http://localhost:8080 — utilisateur et mot de passe du Secret jenkins-admin (variante Helm)
kubectl -n jenkins get secret jenkins-admin -o jsonpath='{.data.jenkins-admin-password}' | base64 -d
```

## Validation

**En CI** (`.github/workflows/validate.yaml`, à chaque PR) : schémas Kubernetes des manifests Kustomize, rendu du chart avec nos values, CRD Argo CD, cohérence de la version du chart.

**Testé sur minikube** (2026-12-14) :

| Test | Résultat |
|---|---|
| `manifests/` sous PSA `restricted` | Pod `Running`, PVC `Bound` |
| Persistance : suppression du pod | Même mot de passe initial avant et après (empreintes SHA-256 identiques) : `jenkins_home` conservé |
| Chart officiel + `values.yaml` sous PSA `restricted` | StatefulSet `2/2 Running`, PVC `Bound`, ConfigMaps JCasC chargées |
| `helm test` du chart | **Refusé par la PSA** (pods de test sans `securityContext`) → désactivé, voir ADR-005 |
| Argo CD v3.6.6, Application multi-source | `Synced` / `Healthy` (premier démarrage > 10 min : téléchargement des plugins) |
| Self-heal : `kubectl scale --replicas=0` manuel | Annulé par Argo CD en ~10 s |

## Améliorations prévues

- [ ] Secrets : Sealed Secrets ou External Secrets Operator
- [ ] Image Jenkins personnalisée avec plugins intégrés (démarrage plus rapide et reproductible, voir [lessons-learned](docs/lessons-learned.md))
- [ ] Ingress + TLS (cert-manager)
- [ ] Pipeline exemple (`Jenkinsfile`) exécuté sur des agents Kubernetes éphémères
- [ ] Sauvegarde de `jenkins_home` (Velero ou snapshot de volume)
- [ ] Renovate pour les montées de version de l'image, du chart et des actions

## Licence

GPL-3.0
