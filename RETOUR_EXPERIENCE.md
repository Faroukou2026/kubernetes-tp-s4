# Retour d'expérience : Faroukou TCHALLA

## Difficultés et solutions
- PC sans virtualisation : travail dans GitHub Codespaces
- YAML tronqué dans le terminal : édition avec `code` et `--dry-run=server`
- Cluster arrêté après une veille : `minikube start`

## Ce que j'ai appris
- Un Deployment pilote un ReplicaSet qui maintient les Pods.
- Le self-healing compare l'état réel à l'état déclaré.
- Le rolling update préserve la disponibilité.
- `describe` et les événements révèlent la cause d'une panne.
- Manifestes, Helm et Terraform ont des usages complémentaires.