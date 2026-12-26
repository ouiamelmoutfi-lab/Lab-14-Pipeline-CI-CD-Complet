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

## Captures GitHub réelles

**Figure 02 — Page principale du dépôt GitHub.**

![Dépôt GitHub Lab 14](captures/02-github-repo.png)

**Figure 03 — Pipeline CI/CD complet réussi (4 jobs verts en 2m 49s, artefact 	est-reports).**

![Actions CI/CD Lab 14](captures/03-github-actions-cicd.png)
