# TP 5 - Kubernetes

## Exercice 1 - Pods et Deployments

### Partie A - Prise en main du cluster

#### Affichage des informations du cluster

```bash
kubectl cluster-info
kubectl get nodes -o wide
```

#### Creation et configuration du namespace

Creation du namespace tp-k8s et definition de celui-ci
comme namespace par defaut.

```bash
kubectl create namespace tp-k8s
kubectl get namespaces
kubectl config set-context --current --namespace=tp-k8s
kubectl config view --minify
kubectl get pods
```

### Partie B - Premier Pod

#### Creation imperative du Pod nginx

Creation d'un Pod contenant un serveur nginx.

```bash
kubectl run nginx-pod --image=nginx:1.27-alpine --port=80
```

#### Observation du Pod

Affichage des informations et des evenements du Pod.

```bash
kubectl get pods -o wide
kubectl describe pod nginx-pod
```

#### Consultation des logs et acces au conteneur

```bash
kubectl logs nginx-pod
kubectl exec -it nginx-pod -- sh
ls
hostname
ls /usr/share/nginx/html
exit
```

#### Test du serveur nginx

Redirection du port 8080 de la machine locale vers
le port 80 du conteneur nginx.

Terminal 1 :

```bash
kubectl port-forward pod/nginx-pod 8080:80
```

Terminal 2 :

```bash
curl http://localhost:8080
```

#### Suppression du Pod

```bash
kubectl delete pod nginx-pod
kubectl get pods
```

#### Creation declarative du Pod nginx

Completion du fichier ex1/pod-nginx.yaml avec les
labels, le port du conteneur et les ressources
requests et limits.

```bash
kubectl apply -f ex1/pod-nginx.yaml
kubectl get pods
kubectl get pod nginx-pod -o yaml
kubectl get pods --show-labels
```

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

## Exercice 2 - Services, Scaling et Rolling Update

### Partie A - Redis et son Service interne

#### Configuration de Redis

Completion du fichier ex2/redis.yaml contenant
un Deployment Redis et un Service de type ClusterIP
exposant le port 6379.

#### Deploiement de Redis

```bash
kind load docker-image redis:7-alpine --name tp
kubectl apply -f ex2/redis.yaml --dry-run=server
kubectl apply -f ex2/redis.yaml
kubectl rollout status deployment/redis
```

#### Observation du Pod et du Service

```bash
kubectl get pods,svc
kubectl get pods -o wide
kubectl get svc redis
kubectl get endpoints redis
kubectl get endpointslices
```

#### Verification du fonctionnement de Redis

```bash
kubectl exec deployment/redis -- redis-cli ping
```

### Partie B - L'application visites derriere un Service

#### Configuration du Deployment visites

Copie du Deployment de l'exercice 1, passage a trois
replicas et ajout de la variable REDIS_HOST=redis.

```bash
cp ex1/deployment-visites.yaml ex2/visites-deployment.yaml
kubectl apply -f ex2/visites-deployment.yaml
kubectl rollout status deployment/visites --timeout=120s
kubectl get pods
kubectl exec deployment/visites -- printenv REDIS_HOST
```

#### Creation du Service visites

Completion du fichier visites-service.yaml avec un
Service ClusterIP redirigeant le port 80 vers le port 5000.

```bash
kubectl apply -f ex2/visites-service.yaml
kubectl get pods
kubectl get svc,endpoints visites
kubectl get endpointslices -l kubernetes.io/service-name=visites
```

#### Test de la resolution DNS

```bash
kubectl run tmp --rm -it --restart=Never --image=busybox:1.36 -- nslookup redis
kubectl run tmp --rm -it --restart=Never --image=busybox:1.36 -- nslookup visites
```

#### Test de la repartition de charge

Envoi de douze requetes HTTP depuis un Pod temporaire.

```bash
kubectl run client --rm -it --restart=Never --image=curlimages/curl -- \
  sh -c 'for i in $(seq 1 12); do curl -s http://visites; done'

kubectl logs -l app=visites --prefix=true --tail=10
```

### Partie C - Acces depuis l'exterieur

#### Acces avec port-forward

Redirection du port local 8080 vers le Service visites
et envoi de dix requetes HTTP.

Terminal 1 :

```bash
kubectl port-forward svc/visites 8080:80
```

Terminal 2 :

```bash
for i in $(seq 1 10); do curl -s http://localhost:8080; done
```

#### Configuration du Service en NodePort

Modification du fichier ex2/visites-service.yaml
en remplacant ClusterIP par NodePort.

```bash
kubectl apply -f ex2/visites-service.yaml
kubectl get svc visites
kubectl get nodes -o wide
```

Recuperation de l'adresse IP du noeud et du NodePort.

```bash
NODE_IP=$(kubectl get node tp-control-plane -o jsonpath='{.status.addresses[?(@.type=="InternalIP")].address}')
NODE_PORT=$(kubectl get svc visites -o jsonpath='{.spec.ports[0].nodePort}')
echo $NODE_IP
echo $NODE_PORT
curl --connect-timeout 5 "http://$NODE_IP:$NODE_PORT"
```

#### Retour au Service ClusterIP

Modification du fichier visites-service.yaml
pour revenir au type ClusterIP.

```bash
kubectl apply -f ex2/visites-service.yaml
kubectl get svc visites
kubectl get pods
kubectl get endpoints visites
```

### Partie D - Scaling

#### Mise a l'echelle imperative

Passage de trois a cinq replicas avec kubectl scale
et observation de la creation des nouveaux Pods.

```bash
kubectl get pods -w
kubectl scale deployment visites --replicas=5
kubectl get deployments
kubectl get pods -l app=visites
kubectl get endpoints visites
kubectl get endpointslices -l kubernetes.io/service-name=visites
```

Test de la repartition de charge :

```bash
kubectl run client --rm -it --restart=Never --image=curlimages/curl -- \
  sh -c 'for i in $(seq 1 12); do curl -s http://visites; done'
```

#### Mise a l'echelle declarative

Modification du nombre de replicas a 2 dans le fichier
ex2/visites-deployment.yaml.

```bash
kubectl apply -f ex2/visites-deployment.yaml
kubectl get pods -w
kubectl get deployments
kubectl get pods
kubectl get endpoints visites
```

#### Passage a zero replica

Suppression temporaire de tous les Pods visites
sans supprimer le Deployment ni le Service.

```bash
kubectl scale deployment visites --replicas=0
kubectl get pods -w
kubectl get pods
kubectl get deployments
kubectl get svc visites
kubectl get endpoints visites
```

Test de l'application sans replica :

```bash
kubectl run client --rm -it --restart=Never --image=curlimages/curl -- \
  sh -c 'for i in $(seq 1 12); do curl -sS --max-time 3 http://visites; done'
```

#### Retour a trois replicas

Modification du fichier YAML et restauration
du nombre initial de replicas.

```bash
sed -i 's/^  replicas: 2$/  replicas: 3/' ex2/visites-deployment.yaml
grep replicas ex2/visites-deployment.yaml
kubectl apply -f ex2/visites-deployment.yaml
kubectl rollout status deployment/visites --timeout=120s
kubectl get pods
kubectl get deployments
kubectl get endpoints visites
```

Verification du fonctionnement de l'application :

```bash
kubectl run client --rm -it --restart=Never --image=curlimages/curl -- \
  sh -c 'for i in $(seq 1 12); do curl -s http://visites; done'
```

### Partie E - Rolling Update

#### Configuration de la strategie de mise a jour

Ajout de la strategie RollingUpdate dans le fichier
ex2/visites-deployment.yaml avec maxSurge=1
et maxUnavailable=0.

```bash
kubectl apply -f ex2/visites-deployment.yaml
kubectl describe deployment visites
```

#### Construction et chargement de la version v2

```bash
docker build -t visites:v2 --build-arg APP_VERSION=v2 app-visites
docker images visites
kind load docker-image visites:v2 --name tp
docker exec tp-control-plane crictl images | grep visites
```

#### Creation du client de surveillance

```bash
kubectl run watcher --restart=Never --image=curlimages/curl -- \
  sh -c 'while true; do curl -s -m 2 http://visites || echo ECHEC; sleep 0.5; done'

kubectl logs -f watcher
```

#### Mise a jour progressive vers la version v2

```bash
kubectl get pods -w
kubectl annotate deployment visites kubernetes.io/change-cause="passage en v2" --overwrite
kubectl set image deployment/visites web=visites:v2
kubectl rollout status deployment/visites
kubectl get pods
kubectl get rs
```

#### Consultation de l'historique

```bash
kubectl rollout history deployment/visites
```

#### Deploiement volontaire d'une image inexistante

```bash
kubectl set image deployment/visites web=visites:v3
kubectl get pods
kubectl rollout status deployment/visites --timeout=30s
kubectl describe pod NOM_DU_POD
kubectl logs watcher --tail=10
```

#### Retour a la version precedente

```bash
kubectl rollout undo deployment/visites
kubectl rollout status deployment/visites --timeout=120s
kubectl get pods
kubectl get rs
kubectl logs watcher --tail=5
kubectl rollout history deployment/visites
```

#### Synchronisation du manifeste YAML

```bash
sed -i 's/image: visites:v1/image: visites:v2/' ex2/visites-deployment.yaml
grep 'image:' ex2/visites-deployment.yaml
kubectl apply -f ex2/visites-deployment.yaml
```

#### Nettoyage de l'exercice 2

```bash
kubectl delete pod watcher --ignore-not-found
kubectl delete -f ex2/
kubectl get pods,deployments,svc,rs
```

## Exercice 3 - ConfigMaps et Secrets

### Partie A - Decouverte avec un Pod de demonstration

#### Creation du ConfigMap et du Secret

Creation des ressources demo-config et demo-secret
avec des valeurs de demonstration.

```bash
kubectl create configmap demo-config --from-literal=COULEUR=bleu --from-literal=MESSAGE="Bonjour"
kubectl create secret generic demo-secret --from-literal=TOKEN=abc123
kubectl get configmap,secret
kubectl get configmap demo-config -o yaml
kubectl get secret demo-secret -o yaml
kubectl describe secret demo-secret
```

#### Decodage du Secret

```bash
kubectl get secret demo-secret -o jsonpath='{.data.TOKEN}' | base64 -d
echo
```

#### Creation du Pod de demonstration

Completion du fichier ex3/demo-pod.yaml avec envFrom,
volumeMounts et volumes.

```bash
kubectl apply -f ex3/demo-pod.yaml --dry-run=server
kubectl apply -f ex3/demo-pod.yaml
kubectl get pods
kubectl wait --for=condition=Ready pod/demo --timeout=120s
```

#### Verification des variables d'environnement

```bash
kubectl exec demo -- env | grep -E 'COULEUR|MESSAGE'
```

#### Verification du montage du Secret

```bash
kubectl exec demo -- ls /etc/secret
kubectl exec demo -- cat /etc/secret/TOKEN
```

#### Suppression du Pod de demonstration

```bash
kubectl delete pod demo
kubectl get pods
kubectl get configmap,secret
```

### Partie B - Deploiement de l'API de taches

Les manifestes Kubernetes sont prepares. Les manipulations
suivantes restent a valider en raison du manque d'espace disque.

#### Construction et chargement de l'image

```bash
docker build -t tasks-api:v1 ex3/api
kind load docker-image tasks-api:v1 --name tp
```

#### Creation des ConfigMaps et du Secret

```bash
kubectl create configmap db-config \
  --from-literal=POSTGRES_DB=tasksdb \
  --from-literal=DB_HOST=db \
  --from-literal=DB_PORT=5432

kubectl create secret generic db-credentials \
  --from-literal=POSTGRES_USER=tpuser \
  --from-literal=POSTGRES_PASSWORD=changeme

kubectl create configmap db-init --from-file=init.sql=ex3/db/init.sql
kubectl create configmap proxy-conf --from-file=default.conf=ex3/proxy/nginx.conf

kubectl get configmap,secret
```

#### Creation des manifestes

- db.yaml : Deployment PostgreSQL, Service ClusterIP,
  ConfigMaps, Secret, volume emptyDir et readinessProbe.
- api-deployment.yaml : Deployment Flask avec deux replicas,
  configuration par envFrom et Service ClusterIP.
- proxy.yaml : Deployment nginx, volume de configuration
  et Service NodePort.

#### Deploiement de l'application

```bash
kubectl apply -f ex3/db.yaml
kubectl rollout status deployment/db --timeout=120s

kubectl apply -f ex3/api-deployment.yaml
kubectl rollout status deployment/api --timeout=120s

kubectl apply -f ex3/proxy.yaml
kubectl rollout status deployment/proxy --timeout=120s
```

#### Verification des ressources

```bash
kubectl get pods,svc
kubectl get deployments
kubectl logs deploy/db
kubectl exec deploy/api -- env | grep -E 'POSTGRES|DB_'
kubectl exec deploy/proxy -- cat /etc/nginx/conf.d/default.conf
```

### Partie C - Tests de l'API

#### Acces a l'API a travers le proxy

Terminal 1 :

```bash
kubectl port-forward svc/proxy 8080:80
```

Terminal 2 :

```bash
curl http://localhost:8080/tasks
```

#### Creation d'une nouvelle tache

```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"title":"Reviser Kubernetes"}' \
  http://localhost:8080/tasks
```

#### Modification d'une tache

```bash
curl -X PUT http://localhost:8080/tasks/1/done
```

#### Affichage des taches

```bash
curl http://localhost:8080/tasks
```

#### Suppression du Pod PostgreSQL

Suppression du Pod de la base de donnees et observation
de sa recreation automatique par le Deployment.

```bash
kubectl delete pod -l app=db
kubectl rollout status deployment/db --timeout=120s
kubectl get pods
kubectl logs deploy/db
```

#### Verification des donnees apres recreation du Pod

```bash
curl http://localhost:8080/tasks
```

Ces tests restent a executer et a valider.

### Partie D - Modification de la configuration

#### Modification du ConfigMap db-config

Modification volontaire de DB_HOST pour utiliser
un nom de Service inexistant.

```bash
kubectl patch configmap db-config --type merge \
  -p '{"data":{"DB_HOST":"db-inconnue"}}'

kubectl exec deploy/api -- env | grep DB_HOST
curl http://localhost:8080/tasks
```

#### Redemarrage du Deployment API

```bash
kubectl rollout restart deployment/api
kubectl rollout status deployment/api
curl http://localhost:8080/tasks
```

#### Restauration de la configuration

```bash
kubectl patch configmap db-config --type merge \
  -p '{"data":{"DB_HOST":"db"}}'

kubectl rollout restart deployment/api
kubectl rollout status deployment/api
curl http://localhost:8080/tasks
```

#### Modification de la configuration nginx

Edition du ConfigMap proxy-conf et ajout de la ligne
add_header X-Served-By tp-k8s; dans le bloc location /.

```bash
kubectl edit configmap proxy-conf
```

La modification est egalement conservee dans le fichier
ex3/proxy/nginx.conf.

Si le ConfigMap contient deja cette ligne lors de sa
creation, utiliser initialement la configuration originale
sans cet en-tete pour reproduire le test.

#### Verification du fichier monte

```bash
kubectl exec deploy/proxy -- cat /etc/nginx/conf.d/default.conf
```

#### Rechargement de nginx et verification

```bash
kubectl exec deploy/proxy -- nginx -s reload
curl -i http://localhost:8080/tasks
```

Ces manipulations restent a valider sur le cluster.

### Partie E - Securite des Secrets

Mise a jour du fichier .gitignore afin d'exclure
les fichiers susceptibles de contenir des identifiants
et des donnees sensibles.

#### Consultation des Secrets

```bash
kubectl get secrets
kubectl describe secret db-credentials
```

#### Nettoyage final du TP

Commandes a executer apres validation de l'ensemble
des exercices :

```bash
kubectl delete namespace tp-k8s
kind delete cluster --name tp
```
