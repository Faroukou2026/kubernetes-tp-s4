# kubernetes-tp-s4 
DevOps — Activité n°4 : Orchestration et Infrastructure as Code

Auteur : Faroukou TCHALLA

Objectif

Déployer et exploiter Nginx sur un cluster Kubernetes local (Minikube), puis le décrire avec des manifestes, un chart Helm et une configuration Terraform.

Environnement

L'énoncé prévoit Windows et Docker Desktop. Mon PC ne permettant pas la virtualisation, j'ai travaillé dans GitHub Codespaces (Linux, 2 CPU, 7,8 Go de RAM). Les commandes PowerShell ont été remplacées par leurs équivalents Bash (grep pour Select-String, curl pour Invoke-WebRequest).

Outil	Version
Docker	29.9.2
kubectl (client / serveur)	1.37.2 / 1.37.0
Minikube	1.39.0
Helm	4.3.1
Terraform (fournisseur kubernetes)	1.17.3 (2.38.0)
Structure
namespace.yaml        Namespace devops-s4
k8s/                  Deployment et Service
helm/nginx-chart/     Chart Helm
terraform/            Namespace géré par Terraform
preuves/              Sorties des commandes
captures/             Captures d'écran
RUNBOOK.md            Diagnostic des pannes
RETOUR_EXPERIENCE.md  Bilan
Reproduire
1. Cluster
bash
minikube start --driver=docker --cpus=2 --memory=4096
kubectl get nodes
2. Manifestes
bash
kubectl apply -f namespace.yaml
kubectl apply -f k8s/
kubectl rollout status deployment/nginx-deployment -n devops-s4
kubectl get deployment,pods,service,endpoints -n devops-s4

Le Deployment définit 2 répliques, des requests et limits, une readiness probe et une liveness probe.

3. Accès
bash
kubectl port-forward service/nginx-service 8080:80 -n devops-s4
curl http://localhost:8080
4. Exploitation
bash
# Scaling
kubectl scale deployment nginx-deployment --replicas=4 -n devops-s4
# Self-healing : supprimer un Pod, un nouveau le remplace
kubectl delete pod <nom-du-pod> -n devops-s4
# Mise à jour puis rollback
kubectl set image deployment/nginx-deployment nginx=nginx:1.27-alpine -n devops-s4
kubectl rollout undo deployment/nginx-deployment -n devops-s4
# Métriques
minikube addons enable metrics-server
kubectl top pods -n devops-s4
5. Helm
bash
helm lint helm/nginx-chart
helm upgrade --install s4-nginx helm/nginx-chart -n devops-s4 --wait
helm upgrade s4-nginx helm/nginx-chart -n devops-s4 --set image.tag=1.27-alpine --wait
helm rollback s4-nginx 1 -n devops-s4 --wait
helm history s4-nginx -n devops-s4
6. Terraform
bash
terraform -chdir=terraform init
terraform -chdir=terraform validate
terraform -chdir=terraform plan -out=tfplan
terraform -chdir=terraform apply tfplan
terraform -chdir=terraform destroy
7. Nettoyage
bash
helm uninstall s4-nginx -n devops-s4
kubectl delete -f k8s/
kubectl delete -f namespace.yaml
minikube stop
Sécurité

Aucun secret n'est nécessaire. Le .gitignore exclut le kubeconfig, les états et les plans Terraform.