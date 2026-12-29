# Runbook : Nginx sur Kubernetes (namespace devops-s4)

## Méthode
1. État : `kubectl get all -n devops-s4`
2. Détail : `kubectl describe pod <pod> -n devops-s4`
3. Journaux : `kubectl logs <pod> -n devops-s4`
4. Événements : `kubectl get events -n devops-s4 --sort-by=.lastTimestamp`

## Incident 1 : image introuvable (provoqué)
- Symptôme : ErrImagePull puis ImagePullBackOff
- Cause : nginx:image-inexistante introuvable
- Impact : service dégradé, un ancien Pod reste actif
- Solution : `kubectl rollout undo deployment/nginx-deployment -n devops-s4`
- Vérification : 2 Pods 1/1, image nginx:1.25-alpine

## Incident 2 : cluster injoignable (rencontré)
- Symptôme : no route to host vers 192.168.49.2:8443
- Diagnostic : `minikube status` (Stopped)
- Solution : `minikube start`

## Incident 3 : métriques indisponibles (rencontré)
- Symptôme : Metrics API not available
- Solution : attendre que metrics-server soit prêt, puis relancer `kubectl top`

## Autres cas
- Pod Pending : vérifier `describe` et les ressources
- CrashLoopBackOff : `kubectl logs <pod> --previous`
- Service sans endpoints : comparer selector et labels