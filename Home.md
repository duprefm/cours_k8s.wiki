# Cycle de vie.
* Lancement d'un pod
> $ kubectl create -f POD_SPECIFICATION.yaml
* Liste des pods
> $ kubectl get pod [-n NAMESPACE]
* Description d'un pod
> $ kubectl describe pod POD_NAME [-n NAMESPACE]
* Logs d'un container d'un pod
> $ kubectl logs POD_NAME [-c CONTAINER_NAME]
* Lancement d'une commande dans un pod existant
> $ kubectl exec POD_NAME [-c CONTAINER_NAME] -- COMMAND

> $ kubectl exec -i -t debug -- sh`
* Suppression d'un pod
> $ kubectl delete pod POD_NAME
## Exemple
* Lancement d'un pod
> $ kubectl create -f nginx-pod.yaml
* Liste des pods présents
> $ kubectl get pods

`NAME    READY   STATUS    RESTARTS   AGE`

`www   1/1     Running   0          42s`

* Lancement d'une commande dans un pod
> $ kubectl exec www -- nginx -v

`nginx version: nginx/1.15.9`
* Shell interactif dans un pod
> $ kubectl exec -t -i www -- /bin/bash

`root@www:/#`
* Détails du pod
> $ kubectl describe pod www
* Suppression d'un pod
> $ kubectl delete pod www

# Forward de port
* commande utilisée pour le développement et debugging
* permet de publier le port d'un pod sur la machine hôte
> $ kubectl port-forward POD_NAME HOST_PORT:CONTAINER_PORT

> $ kubectl port-forward www 8080:80

# Services
## Différents types
* ClusterIP (défault) : exposition a l'intérieur du cluster
  * via SERVICE_NAME
  * via SERVICE_NAME.NAMESPACE (si pod sur un autre namaspace)
* NodePort : exposition vers l'extérieur
* LoadBalancer : intégration avec un Cloud Provider
  * AWS, GCE, Azure,...
* ExternalName : défini un alias vers un service extérieur au cluster
## Cycle de vie
* Lancement d'un service
> $ kubectl create -f SERVICE_SPECIFICATION.yaml
* Description d'un service
> $ kubectl describe svc SERVICE_NAME
* Suppression d'un service
> $ kubectl delete scv SERVICE_NAME
# Service NodePort.
## Exemple.
* Exposer a l'extérieur d'un cluster le retour d'un container qui affiche le nom d'une ville.
> kubectl create -f .\api.yaml

> kubectl create -f .\city-nodeport.yaml

# Deployment
## Lancement du Deployment
> $ kubectl create -f vote-deployment.yaml

## Liste des Deployments
> $ kubectl get deploy

## Liste des ReplicasSets
> $ kubectl get rs

## Liste des Pods
> $ kubectl get pod

* Lancement d'un deployment avec kubectl run.
> $ kubectl run vote-dep --image instavote/vote --replicas 2

# Stratégies de mise a jour d'un Deployment.
* recreate
  * supprime l'ancienne version et créé la nouvelle.
* rolling update
  * release graduelle de la nouvelle verion
* blue/green
  * ancienne et nouvelle version deployées ensembles.
  * mise a jour du trafic via le service exposant l'application.
* canary
  * nouvelle version pour un sous-ensemble d'utilisateurs
* a/b testing
  * nouvelle version pour un sous-ensemble définis d'utilisateurs (basés sur headers HTTP, cookie,...)
  * ex:test d'une nouvelle fonctionalité.

## Mise a jour d'un depolyment : rolling update.
* Création d'un deployment a partir d'un fichier de spécifications.
> $ kubectl create -f vote-deployment.yaml --record=true

* 1ére mise a jour de l'image du container vote défini dans la spécification.
> $ kubectl set image deployment/vote-deploy vote=instavote/vote:indent

* 2nde mise a jour de l'image
> $ kubectl set image deployment/vote-deploy vote=instavote/vote:movies

* Liste des ReplicaSets pour ce deployment
> $ kubectl get rs

## Mise a jour d'un depolyment : historique.
> $ kubectl rollout history deploy/vote-deploy

> $ kubectl describe deploy/vote-deploy

## Mise a jour d'un depolyment : rollback.
> $ kubectl rollout undo deployment/vote-deploy

> $ kubectl rollout undo deployment/vote-deploy --to-revision=1

## Exemple Voting app.
[https://github.com/dockersamples/example-voting-app](Docker voting app)

# Secrets.
## Création de secret de type generic.
* Création de fichiers contenant les credentials de connexion a un service tiers
> $ echo -n "admin" > ./username.txt

> $ echo -n "45fe3efa" > ./password.txt

* Création de l'objet Secret avec kubectl.
> $ kubectl create secret generic service-creds --from-file=./username.txt --from-file=./password.txt

* Création depuis des valeurs littérales
> $ kubectl create secret generic service-creds2 --from-literal=username=admin --from-literal=password=45fe3efa

* Liste des secrets presents
> $ kubectl get secrets

## Obtention des valeurs des secrets.
* Inspection du contenu de l'objet.
> $ kubectl describe secrets/service-creds

* Détails de la spécification de l'objet.
> $ kubectl get secrets/service-creds -o yaml

Les valeurs du marqueur data sont encodé en base64, pour décoder:
> $ echo "val" | base64 -D
# Configmap
Permet de gérer la configuration d'une application.
## Méthodes de création.
* A partir du'un fichier.
> $ kubectl create configmap <CONFIGMAP_NAME> --from-file=<CONFIGMAP_FILE>

* Voir une configmap.
> $ kubectl get cm <CONFIGMAP_NAME> -o yaml

# Namespaces.
## Gestion.
* Création d'un deployment dans un namespace.
> $ kubectl run <DEP_NAME> --namespace <NAMESPACE_NAME> --replicas <NB> --image <IMAGE_NAME>

# Persistent Volumes.
## Gestion.
* Création.
> kubectl create -f .\pv.yaml
* Liste des pv crés
> kubectl get pv
* Liste des pods utilisant un pv.
> kubectl get pvc