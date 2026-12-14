# jenkins-k8s — Déployer Jenkins sur Kubernetes

Manifests Kubernetes minimaux pour lancer Jenkins dans un cluster de test, par exemple **minikube**.

## Contenu

| Fichier | Ressource | Détail |
|---|---|---|
| `jenkins-deployment.yaml` | `Deployment` | 1 réplica `jenkins/jenkins:lts-jdk11`, port 8080, requests 100m/128Mi, limits 250m/256Mi, volume `jenkins-home` en `emptyDir` |
| `jenkins-service.yaml` | `Service` | Type `NodePort`, port 8080 (le NodePort est attribué automatiquement par Kubernetes) |

## Déploiement

```bash
kubectl create namespace jenkins
kubectl apply -f jenkins-deployment.yaml -n jenkins
kubectl apply -f jenkins-service.yaml -n jenkins

kubectl get pods,svc -n jenkins
```

## Accès

```bash
# Port attribué au Service
kubectl get svc jenkins -n jenkins -o jsonpath='{.spec.ports[0].nodePort}'
# IP du nœud (minikube)
minikube ip
# ou plus simple :
minikube service jenkins -n jenkins --url
```

Mot de passe administrateur initial :

```bash
kubectl exec -n jenkins deploy/jenkins -- cat /var/jenkins_home/secrets/initialAdminPassword
```

## Limites connues et améliorations prévues

Ce dépôt est une **base de laboratoire** :

- `emptyDir` : toute la configuration Jenkins est **perdue** au redémarrage du pod. Prévu : `PersistentVolumeClaim`.
- Image `lts-jdk11` : Jenkins ne prend plus en charge Java 11. Prévu : `jenkins/jenkins:lts-jdk17` ou `lts-jdk21`, avec une version épinglée.
- 256Mi de mémoire est trop peu pour un usage réel de Jenkins.
- Pas de `readinessProbe` / `livenessProbe`, pas de `securityContext`, pas de `ServiceAccount` dédié pour des agents Kubernetes.
- Prévu ensuite : passer au chart Helm officiel `jenkins/jenkins` et le déployer en GitOps.

## Licence

GPL-3.0
