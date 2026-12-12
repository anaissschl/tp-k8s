# TP 5 - Kubernetes

## Exercice 1 - Pods et Deployments

### Partie A - Prise en main du cluster

- Création du cluster Kubernetes avec kind.
- Vérification du fonctionnement du cluster.
- Création du namespace tp-k8s.
- Configuration du namespace par défaut.

**Q1 :** Un namespace permet d'organiser et d'isoler
logiquement les ressources d'un cluster Kubernetes.
La commande kubectl delete namespace tp-k8s permet
de supprimer les ressources de ce namespace.
### Partie C - Un Pod pour l'application visites

#### Etape 8 - Construction et chargement de l'image

Construction de l'image Docker et chargement dans le cluster kind.

```bash
docker build -t visites:v1 app-visites
docker images visites
kind load docker-image visites:v1 --name tp

#### Etape 9 - Creation et test du Pod visites

Completion du manifeste pod-visites.yaml,
creation du Pod et test de l'application.

```bash
kubectl apply -f ex1/pod-visites.yaml
kubectl get pods -o wide
kubectl port-forward pod/visites-pod 8080:5000
curl http://localhost:8080/
```
#### Etape 10 - Simulation d'un plantage

Arret volontaire du processus de l'application et
observation du redemarrage automatique du conteneur.

```bash
curl http://localhost:8080/crash
kubectl get pods
kubectl describe pod visites-pod
kubectl get pod visites-pod -o jsonpath='{.spec.restartPolicy}'
```
#### Etape 11 - Suppression du Pod visites

Suppression du Pod et observation des ressources restantes.

```bash
kubectl delete pod visites-pod
kubectl get pods
```
### Partie D - Deployment

#### Creation du Deployment

Completion du fichier deployment-visites.yaml avec deux
replicas, les selectors, les labels, les sondes de sante
et les ressources.

```bash
kubectl apply -f ex1/deployment-visites.yaml
kubectl rollout status deployment/visites
kubectl get deployments,replicasets,pods
kubectl get pods --show-labels
```

#### Suppression et recreation automatique d'un Pod

Observation des Pods en temps reel et suppression
d'un Pod du Deployment.

```bash
kubectl get pods -w
kubectl delete pod $(kubectl get pods -l app=visites -o jsonpath='{.items[0].metadata.name}')
kubectl get pods
```

#### Simulation d'un plantage et d'une panne applicative

Test du redemarrage automatique du conteneur et
observation des sondes readinessProbe et livenessProbe.

```bash
kubectl port-forward deploy/visites 8080:5000
curl http://localhost:8080/crash
kubectl get pods -w
kubectl port-forward deploy/visites 8080:5000
curl http://localhost:8080/sick
kubectl get pods -w
kubectl describe pods -l app=visites
```

#### Nettoyage de l'exercice 1

```bash
kubectl delete deployment visites
kubectl delete pod nginx-pod
kubectl get pods
kubectl get deployments
kubectl get replicasets
```
