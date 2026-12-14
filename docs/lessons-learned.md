# Lessons learned

Constats faits pendant les tests sur minikube le 2026-12-14 (minikube v1.39, Kubernetes v1.37, Argo CD v3.6.6, chart 5.15.10).

## 1. Un chart officiel n'est pas forcément compatible avec la PSA `restricted`
Le contrôleur Jenkins du chart respecte le profil `restricted`, mais pas les pods du hook `helm test` : ils n'ont pas de `securityContext` et l'admission les refuse.
**Leçon :** activer la PSA `restricted` dès le début permet de trouver ces écarts. Corriger dans les values (`controller.testEnabled: false`) plutôt qu'assouplir le namespace.

## 2. Télécharger les plugins au démarrage rend le déploiement fragile
Avec un PVC neuf, l'init container a mis plus de 10 minutes à télécharger `plugin-versions.json` puis environ 70 plugins depuis un miroir. Pendant ce temps, Argo CD affichait `Synced` / `Progressing`. Un premier test équivalent avait pris moins de 2 minutes.
**Leçon :** le temps de démarrage dépend du réseau et des miroirs Jenkins. La cible est une image personnalisée avec les plugins intégrés au build, ce qui rend le démarrage rapide et reproductible.

## 3. Comment prouver la persistance sans exposer de secret
Pour vérifier que `jenkins_home` survit à la suppression du pod, j'ai comparé l'empreinte SHA-256 du mot de passe initial lu dans les logs avant et après le redémarrage. Le mot de passe n'est jamais affiché.
Le message « initial setup is required » n'est pas une preuve : Jenkins le réaffiche à chaque démarrage tant que l'assistant n'est pas terminé.

## 4. `selfHeal` fonctionne immédiatement
Un `kubectl scale statefulset jenkins --replicas=0` manuel a été annulé par Argo CD en 10 secondes environ. Dans ce mode, le cluster n'est plus un endroit où l'on modifie la configuration : on la modifie dans Git.

## 5. Avertissement non bloquant à surveiller
Le contrôleur journalise `Signature verification failed in update site ... Path does not chain with any of the trust anchors` lors de la vérification périodique de l'update center. Les plugins installés par l'init container ont pourtant été validés par checksum. Cause non identifiée à ce stade : à investiguer.
