# Lab 14 — Pipeline CI/CD Complet : GitHub Actions, SonarQube et Docker

Pipeline CI/CD complet pour une application Spring Boot : `build` (compilation, tests JUnit, artefact `test-reports`) → `sonarqube` (Quality Gate si `SONAR_TOKEN` et `SONAR_HOST_URL` sont définis) → `docker-build` (multi-stage) → `push` (publication sur GHCR).

## Exécution locale

```bash
mvn -B clean test
docker build -t myapp:latest .
```

## Captures

**Figure 01 — Compilation et tests unitaires Spring Boot (`mvn -B clean test`).**

![Maven test](captures/01-maven-test.png)

> **Remarque :** L'analyse SonarQube complète et le push Docker Hub nécessitent les secrets `SONAR_TOKEN`, `SONAR_HOST_URL`, `DOCKER_USERNAME` et `DOCKER_PASSWORD`. Le pipeline GitHub Actions exécute réellement `build`, `docker-build` et la publication `push` vers **GHCR**.
