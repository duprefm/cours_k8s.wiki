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
> NAME    READY   STATUS    RESTARTS   AGE

> nginx   1/1     Running   0          42s
