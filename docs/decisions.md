# Décisions techniques

Format court inspiré des ADR (Architecture Decision Records) : contexte → décision → conséquences.

## ADR-001 — Chart Helm officiel plutôt qu'un chart maison
- **Contexte :** un contrôleur Jenkins de production demande beaucoup de choses : StatefulSet, PVC, JCasC, agents Kubernetes, RBAC, sidecar de rechargement de configuration.
- **Décision :** utiliser le chart officiel `jenkins/jenkins` et ne versionner que `helm/values.yaml`.
- **Conséquences :** moins de YAML à maintenir et des mises à jour suivies par la communauté. En contrepartie, il faut lire le `values.yaml` du chart à chaque montée de version.

## ADR-002 — Garder des manifests bruts (`manifests/`)
- **Contexte :** le chart masque les briques Kubernetes de base.
- **Décision :** conserver une variante minimale en Kustomize, durcie avec les mêmes principes.
- **Conséquences :** la variante est pédagogique et sert de point de comparaison. Elle n'a pas d'agents Kubernetes ni de JCasC. Ce n'est pas la cible de production.

## ADR-003 — Versions épinglées partout
- **Décision :** image `2.580.3-lts-jdk21`, chart `5.15.10`, GitHub Actions épinglées par SHA, kubeconform `v0.8.0`.
- **Pourquoi :** un déploiement doit être reproductible. `latest`, ou une plage de versions, change sans qu'aucun commit ne le montre.
- **Conséquences :** les montées de version passent par une Pull Request. Prévu : automatiser ces PR avec Renovate.

## ADR-004 — Java 21
- **Contexte :** Java 11 n'est plus pris en charge par Jenkins. Le chart utilise par défaut le label `jdk25`.
- **Décision :** `jdk21`, une LTS Java mature, avec le même tag pour les deux variantes.

## ADR-005 — Pod Security « restricted » sur le namespace
- **Décision :** label `pod-security.kubernetes.io/enforce: restricted`, posé par `manifests/namespace.yaml` et par `managedNamespaceMetadata` côté Argo CD.
- **Conséquences :** non-root, seccomp `RuntimeDefault`, capabilities supprimées et pas d'escalade de privilèges sont imposés par le cluster, pas seulement par convention. Le hook `helm test` du chart ne respecte pas ce profil : il est désactivé (`controller.testEnabled: false`).

## ADR-006 — Aucun secret dans Git
- **Décision :** le mot de passe admin vient d'un Secret `jenkins-admin` créé hors de Git (`controller.admin.existingSecret`).
- **Conséquences :** il y a une étape manuelle avant la première synchronisation. Prévu : Sealed Secrets ou External Secrets Operator.

## ADR-007 — GitOps avec Argo CD, Application multi-source
- **Décision :** le chart provient du dépôt Helm officiel et les values de ce dépôt Git (`$values`). Sync automatique avec `prune` et `selfHeal`. Un `AppProject` limite les sources et la destination.
- **Conséquences :** Git est la seule source de vérité : une modification manuelle dans le cluster est annulée.

## ADR-008 — Service `ClusterIP`
- **Décision :** pas de `NodePort` ; l'accès se fait par `port-forward` en laboratoire.
- **Prévu :** un Ingress avec TLS (cert-manager) pour un accès réel.
