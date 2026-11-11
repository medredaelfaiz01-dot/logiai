# ADR 004 : Conteneurisation et déploiement de LogiAI avec Docker

- **Statut :** Acceptée
- **Date :** 11 novembre 2026

## 1. Contexte

Après la sécurisation de l'API FastAPI, nous souhaitons faciliter le déploiement de LogiAI et garantir un environnement d'exécution reproductible.

L'application comprend :
- Une API développée avec FastAPI.
- Un modèle de Machine Learning stocké dans `models/`.
- Des données dans `data/`.
- Une interface Web HTML.
- Un mécanisme d'authentification par clé API.

## 2. Décision

Nous avons choisi Docker et Docker Compose pour conteneuriser et orchestrer LogiAI.

L'architecture comprend deux services :

### Service API

- Image de base : `python:3.11-slim`.
- Serveur : Uvicorn.
- Port interne : `8000`.
- Variables d'environnement chargées depuis `.env`.
- Volumes montés :
  - `./models:/app/models`
  - `./data:/app/data`
- Healthcheck basé sur `/health`.

### Service Web

- Image de base : `nginx:alpine`.
- Serveur Web et reverse proxy.
- Port publié : `8080`.
- Interface HTML copiée dans le répertoire Web de Nginx.
- Requêtes `/api/` transférées vers le service API.

### Orchestration

Docker Compose gère les deux services, leur réseau commun et leur cycle de vie.

Le démarrage du service Web dépend de l'état de santé de l'API (`service_healthy`).

## 3. Sécurité

Les mesures suivantes ont été retenues :

- Le fichier `.env` est exclu de l'image grâce à `.dockerignore`.
- Les clés API sont transmises au conteneur via `env_file`.
- Les dossiers `.venv`, `.git`, les caches et les tests sont exclus du contexte Docker.
- L'API n'expose pas directement son port sur l'hôte dans la configuration Compose finale.
- Nginx sert de point d'entrée HTTP pour l'application.

Le fichier `.env` ne doit jamais être ajouté au dépôt Git.

## 4. Conséquences

### Avantages

- Déploiement reproductible.
- Séparation entre API et interface Web.
- Communication entre services via le réseau Docker.
- Persistance des modèles et données grâce aux volumes.
- Vérification automatique de la disponibilité de l'API.
- Redémarrage simplifié avec Docker Compose.

### Limites

- La construction des images nécessite Docker.
- L'image de l'API est relativement volumineuse.
- Les secrets transmis par variables d'environnement doivent être protégés sur l'hôte.
- Le déploiement actuel est adapté à un environnement de TP et non à une infrastructure de production complète.

## 5. Validation

Les tests suivants ont été réalisés avec succès :

| Vérification | Résultat |
|---|---|
| Construction de l'image API | Réussie |
| Construction de l'image Web | Réussie |
| Démarrage avec Docker Compose | Réussi |
| Healthcheck de l'API | Healthy |
| Accès à l'interface Web | HTTP 200 OK |
| Accès à `/api/health` via Nginx | Réussi |
| Prédiction via `/api/v1/predict` | Réussie |
| Montage des volumes | Confirmé |
| Arrêt et redémarrage des services | Réussis |

## 6. Conclusion

La conteneurisation de LogiAI avec Docker et Docker Compose a été retenue et validée.

Cette architecture sépare l'API du serveur Web, facilite le déploiement et permet de conserver les données et modèles en dehors du cycle de vie des conteneurs.
