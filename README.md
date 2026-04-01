# VitalSync

## Description du projet

VitalSync est une application web simple avec un front-end statique et une API back-end Node.js (Express). Le projet est conteneurise avec Docker, orchestre avec Docker Compose, et automatise via une pipeline CI/CD GitHub Actions.

L'objectif pedagogique est de mettre en place une chaine complete de qualite et de deploiement: lint, tests unitaires, build/push d'images Docker, puis deploiement de staging avec verification de sante.

## Architecture

Le systeme est compose de trois services:

- Front-end Nginx servant la page statique
- Back-end Express exposant les routes API
- Base de donnees PostgreSQL

Le front-end appelle l'API via /api/* et Nginx proxyfie vers le back-end.

```mermaid
flowchart LR
	U[Utilisateur Navigateur] --> I[Ingress ou acces HTTP]
	I --> F[Frontend Nginx]
	F -->|/api/*| B[Backend Express :3000]
	B --> D[(PostgreSQL :5432)]
```

## Prerequis local

Pour executer le projet localement:

- Docker Desktop (avec Docker Compose v2)
- Git
- Optionnel pour execution hors conteneur: Node.js 20+

## Lancer l'application avec Docker Compose

Depuis la racine du projet:

```bash
docker compose up -d --build
```

Verifier les conteneurs:

```bash
docker compose ps
```

Arreter la stack:

```bash
docker compose down
```

Arreter et supprimer aussi le volume PostgreSQL:

```bash
docker compose down -v
```

Acces local:

- Front-end: http://localhost:8080
- Back-end health: http://localhost:3000/health

## Variables d'environnement

Les variables sensibles ne sont pas stockees en clair dans les manifests ni dans le workflow CI. Le projet fournit un fichier exemple a copier:

```bash
cp .env.example .env
```

Le fichier .env est ignore par Git.

## Pipeline CI/CD (GitHub Actions)

Le workflow est defini dans .github/workflows/ci-cd.yml.

### Declencheurs

- Push sur main et develop
- Pull Request vers main et develop

### Etape 1: Lint et tests

La pipeline installe les dependances du back-end, execute ESLint, puis lance les tests unitaires Jest.

### Etape 2: Build Docker

La pipeline construit les images backend et frontend, les tag avec le SHA du commit, puis les pousse vers GHCR (GitHub Container Registry).

### Etape 3: Deploiement staging

La pipeline lance docker compose up -d --build sur l'environnement de test, puis verifie l'endpoint /health du back-end. Si le health check echoue, la pipeline echoue.

## Choix techniques et justifications

- Docker Compose pour orchestrer rapidement les trois services en local et en staging CI.
- Reseau bridge dedie pour isoler les conteneurs du projet.
- Volume persistant PostgreSQL pour conserver les donnees entre redemarrages.
- GHCR comme registry, car il est integre nativement a GitHub Actions.
- Tag d'image par SHA de commit pour assurer tracabilite et reproductibilite (plus fiable que latest).
- Kubernetes manifests rediges en complement pour la projection en environnement cluster (Deployment, Service, Ingress, Secret).

## Verification de coherence

Ce README est aligne avec les fichiers techniques du projet:

- Docker Compose: docker-compose.yml
- CI/CD: .github/workflows/ci-cd.yml
- Front-end containerise: frontend/Dockerfile et frontend/nginx.conf
- Back-end tests/lint: backend/package.json et backend/eslint.config.cjs
- Variables d'environnement: .env.example
