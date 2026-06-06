# TD noté — Déploiement Kubernetes — Mini Todo

## Pré-requis

```bash
docker version
k3d version
kubectl version --client
```

## Création / démarrage du cluster

```bash
# Le cluster tp-k3d existait déjà avec le bon mapping de port 8080:80
k3d cluster start tp-k3d

# Vérification des nœuds
kubectl get nodes
# Attendu : 3 nœuds en Ready (1 control-plane + 2 agents)
```

## Étape 1 — Création du Secret (mode impératif)

```bash
kubectl create secret generic backend-secret --from-literal=admin-token=s3cr3t-token-td

# Vérification
kubectl get secret backend-secret
# Attendu : TYPE Opaque, DATA 1
```

## Étape 2 — ConfigMap

```bash
kubectl apply -f manifests/02-configmap.yaml

# Vérification
kubectl get configmap frontend-config
# Attendu : DATA 2
```

## Étape 3 & 4 — Deployments et Services (ordre important)

```bash
# Le Service backend doit exister avant le pod backend
kubectl apply -f manifests/05-service-back.yaml
kubectl apply -f manifests/03-deployment-back.yaml

# Le Service frontend doit exister avant les pods frontend (nginx résout le DNS au démarrage)
kubectl apply -f manifests/06-service-front.yaml
kubectl apply -f manifests/04-deployment-front.yaml
```

## Vérifications après déploiement

```bash
# Pod backend : doit afficher 1 pod READY 1/1
kubectl get pods -l app=backend

# Pods frontend : doit afficher 2 pods READY 1/1
kubectl get pods -l app=frontend

# État global des ressources
kubectl get pods,svc,deployment,configmap,secret
```

## Étape 5 — Test dans le navigateur

Ouverture de http://localhost:8080 → interface bleue v1.0, ajout et suppression de todos.

## Étape 6 — Rolling update v1 → v2

```bash
# Modification de l'image dans le manifest (1.0 → 2.0)
# puis application
kubectl apply -f manifests/04-deployment-front.yaml

# Suivi du rollout
kubectl rollout status deployment/frontend
```

Résultat : interface violette/orange avec le badge "v2.0 — NEW".

## Étape 7 — Test du Secret avec curl

```bash
# Cas 1 — sans token : doit retourner 401
curl -s -o /dev/null -w "%{http_code}" -X POST http://localhost:8080/api/admin/clear

# Cas 2 — avec le bon token : doit retourner 200 et vider les todos
curl -s -o /dev/null -w "%{http_code}" -X POST http://localhost:8080/api/admin/clear -H "X-Admin-Token: s3cr3t-token-td"
```

## Captures d'écran

| Fichier | Description |
|---------|-------------|
| `screenshots/app-v1.png` | Application v1 — interface bleue |
| `screenshots/app-v2.png` | Application v2 — interface violette après rolling update |
| `screenshots/kubectl-get-all.png` | État global des ressources Kubernetes déployées |

## Q1 — Que se passe-t-il si vous supprimez manuellement un pod frontend ? Pourquoi ?

Le pod est automatiquement recréé par le Deployment. Kubernetes compare en permanence l'état réel du cluster (nombre de pods en cours) avec l'état désiré déclaré dans le Deployment (`replicas: 2`). Dès qu'un pod disparaît, le ReplicaSet détecte l'écart et en recrée un nouveau pour revenir à 2 réplicas. C'est le principe d'**auto-healing** de Kubernetes : l'opérateur ne gère pas les pods individuellement, il déclare un état désiré et Kubernetes se charge de le maintenir en permanence.
