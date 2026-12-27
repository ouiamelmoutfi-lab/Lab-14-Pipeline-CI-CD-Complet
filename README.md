# Lab 14 — Pipeline CI/CD Complet : GitHub Actions, SonarQube et Docker

Réalisation complète et réelle du Lab 14 : application Spring Boot `3.3.5` (Java 17), tests unitaires JUnit 5, `Dockerfile` multi-stage, `sonar-project.properties`, et pipeline GitHub Actions complet à 4 jobs séquentiels (`build` → `sonarqube` → `docker-build` → `push` vers **GHCR**), **tous verts** en `2m 49s` avec l'artefact `test-reports` (`3.34 KB`). L'image publiée sur GHCR (`ghcr.io/ouiamelmoutfi-lab/lab-14-pipeline-ci-cd-complet:latest`) a ensuite été **réellement téléchargée (`docker pull`) et exécutée localement** sur le port `8092`.

- **Package GHCR public :** https://github.com/ouiamelmoutfi-lab/Lab-14-Pipeline-CI-CD-Complet/pkgs/container/lab-14-pipeline-ci-cd-complet

> **Remarques :**
> - Le job `sonarqube` s'active automatiquement dès que les secrets `SONAR_TOKEN` et `SONAR_HOST_URL` sont ajoutés au dépôt. Sans ces secrets, le pipeline reste vert en ignorant le scan SonarQube.
> - Le port `8080` étant déjà occupé sur le poste hôte, le conteneur de vérification a été publié sur `8092:8080`.

## Préparation, code source et pipeline

**Figure 01 — Prérequis et structure du projet.** Java, Maven `3.9.9`, Docker `29.9.2`.

![Prérequis Lab 14](captures/01-prerequis.png)

**Figure 02 — Contrôleur `HelloController.java` (`/hello`) et test JUnit `DemoApplicationTests.java`.**

![Code source et tests](captures/02-code-source.png)

**Figure 03 — `Dockerfile` multi-stage et `sonar-project.properties`.**

![Dockerfile et SonarQube](captures/03-dockerfile-et-sonar.png)

**Figure 04 — Structure du workflow `.github/workflows/ci-cd.yml` (4 jobs enchaînés + nom GHCR en minuscules).**

![Workflow CI/CD](captures/04-workflow-cicd.png)

**Figure 05 — Exécution locale des tests unitaires (`mvn -B clean test`) et rapport Surefire.**

![Tests Maven](captures/05-maven-test.png)

## Exécution réelle de l'image publiée sur GHCR

**Figure 06 — `docker pull` réel depuis GHCR.** Digest : `sha256:b4bac047c29b3de257a7adfeaf41e0f0f293395eed87797ecd81ed425a0a9424`.

![Pull réel GHCR](captures/06-pull-ghcr.png)

**Figure 07 — Exécution du conteneur (`-p 8092:8080`) et test `curl /hello`.** Réponse : `Hello from Spring Boot!`.

![Run GHCR](captures/07-run-ghcr.png)

**Figure 08 — Logs Spring Boot (`docker logs --tail 18 lab14-app`).**

![Logs conteneur](captures/08-logs-ghcr.png)

**Figure 09 — Taille et historique des couches (`docker images` & `docker history`).**

![Image et couches](captures/09-image-info.png)

## Captures GitHub, Actions et GHCR réelles

**Figure 10 — Page principale du dépôt GitHub.**

![Dépôt GitHub Lab 14](captures/10-github-repo.png)

**Figure 11 — Pipeline GitHub Actions réussi (4 jobs verts en `2m 49s`, artefact `test-reports`).**

![Actions CI/CD Lab 14](captures/11-github-actions-cicd.png)

**Figure 12 — Package public publié sur GitHub Container Registry (GHCR).**

![Package GHCR Lab 14](captures/12-github-package-ghcr.png)

## Publication réelle sur Docker Hub et navigateur

- **Docker Hub :** https://hub.docker.com/r/ouiam111oui/lab-14-pipeline-ci-cd-complet/tags

**Figure 13 — `docker push` réel (`1.0` et `latest`), `docker rmi` et `docker pull` depuis Docker Hub.**

![Docker Hub push pull](captures/13-dockerhub-push-pull.png)

**Figure 14 — Dépôt et tags `latest` / `1.0` publiés en réel sur Docker Hub (`122.09 MB`).**

![Tags Docker Hub Lab 14](captures/14-dockerhub-tags.png)

**Figure 15 — Application Spring Boot servie depuis l'image du pipeline dans le navigateur (`http://localhost:8092/hello`).**

![Navigateur hello Lab 14](captures/15-browser-hello.png)
