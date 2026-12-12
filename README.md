# Spring Boot DevOps - Amal Cherif (2C-ACC1)

Backend Spring Boot "Gestion des Projets" avec pipeline CI/CD Jenkins.

## Pipeline CD
Git -> Jenkins -> Build & Test Maven -> Docker Build -> Docker Push -> Deploiement MySQL -> Deploiement backend-app -> Verification avec logs

## Image Docker
amalcherif555/backend-app:latest (registre prive Docker Hub)

## Acces
API : http://localhost:8089/entreprise/all
