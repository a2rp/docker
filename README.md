# Docker Notes

![docker notes overview](screenshot.png)

A beginner-friendly, hands-on course for learning Docker from the first container through image building, storage, networking, Compose, security, testing, and complete projects.

This course contains **70 lessons**. Each lesson includes clear explanations, practical examples, solved exercises, and a worked coding challenge or project. The notes use original lesson names and keep examples self-contained.

## Who these notes are for

These notes are for learners who want to package and run applications in containers. Basic command-line and web development familiarity is helpful, but the early lessons explain the Docker foundations.

## What you will learn

- Understand images, containers, registries, the Docker client, and the engine.
- Run and inspect containers, map ports, read logs, and manage resource lifecycles.
- Build useful Docker images with Dockerfiles, build cache, `.dockerignore`, and multi-stage builds.
- Persist data with volumes, share project files with bind mounts, and connect containers with networks.
- Describe multi-service applications with Compose and manage health, configuration, and secrets.
- Apply least privilege, protect the Docker daemon, test images, and plan releases safely.

## Before you begin

- A computer with a compatible Docker engine and command-line tools.
- A terminal and code editor.
- A practice project with fictional data.
- Review commands before running them; cleanup commands can remove containers, images, and data.

## How to study

1. Start at Lesson 001 and follow the order.
2. Type each command and change the sample names and values.
3. Attempt the exercise before reading its answer.
4. Complete each coding challenge and compare it with the worked solution.
5. Use disposable data for databases, mounts, and deployment practice.
6. Finish with the guided projects, solved quiz, glossary, and study plan.

## Lessons

### Foundations and container basics

- [Lesson 001 - Start the Docker Learning Roadmap](lessons/001-start-the-docker-learning-roadmap.md)
- [Lesson 002 - Understand Containers, Images, and Registries](lessons/002-understand-containers-images-and-registries.md)
- [Lesson 003 - Compare Containers and Virtual Machines](lessons/003-compare-containers-and-virtual-machines.md)
- [Lesson 004 - Understand Docker Architecture and Components](lessons/004-understand-docker-architecture-and-components.md)
- [Lesson 005 - Choose a Docker Installation for Your System](lessons/005-choose-a-docker-installation-for-your-system.md)
- [Lesson 006 - Install Docker and Verify the Setup](lessons/006-install-docker-and-verify-the-setup.md)
- [Lesson 007 - Use the Docker Command Line](lessons/007-use-the-docker-command-line.md)
- [Lesson 008 - Run Your First Container](lessons/008-run-your-first-container.md)
- [Lesson 009 - Understand Container Lifecycle and State](lessons/009-understand-container-lifecycle-and-state.md)
- [Lesson 010 - Name, Inspect, and Explore Containers](lessons/010-name-inspect-and-explore-containers.md)

### Ports, commands, images, and registries

- [Lesson 011 - Publish Container Ports and Test Apps](lessons/011-publish-container-ports-and-test-apps.md)
- [Lesson 012 - Pass Environment Variables to Containers](lessons/012-pass-environment-variables-to-containers.md)
- [Lesson 013 - Read Container Logs and Run Commands Inside](lessons/013-read-container-logs-and-run-commands-inside.md)
- [Lesson 014 - Start, Stop, Restart, and Remove Containers](lessons/014-start-stop-restart-and-remove-containers.md)
- [Lesson 015 - Clean Up Unused Containers, Images, and Resources](lessons/015-clean-up-unused-containers-images-and-resources.md)
- [Lesson 016 - Find, Pull, and Tag Container Images](lessons/016-find-pull-and-tag-container-images.md)
- [Lesson 017 - Push Images to a Container Registry](lessons/017-push-images-to-a-container-registry.md)
- [Lesson 018 - Understand Image Layers and Build Cache](lessons/018-understand-image-layers-and-build-cache.md)
- [Lesson 019 - Write Your First Dockerfile](lessons/019-write-your-first-dockerfile.md)
- [Lesson 020 - Choose a Base Image with `FROM`](lessons/020-choose-a-base-image-with-from.md)

### Dockerfiles and image design

- [Lesson 021 - Use `RUN` and `WORKDIR` to Prepare an Image](lessons/021-use-run-and-workdir-to-prepare-an-image.md)
- [Lesson 022 - Copy and Add Files to an Image](lessons/022-copy-and-add-files-to-an-image.md)
- [Lesson 023 - Configure `CMD` and `ENTRYPOINT`](lessons/023-configure-cmd-and-entrypoint.md)
- [Lesson 024 - Use `ARG` and `ENV` for Build and Runtime Settings](lessons/024-use-arg-and-env-for-build-and-runtime-settings.md)
- [Lesson 025 - Document Ports and Run as a Non-Root User](lessons/025-document-ports-and-run-as-a-non-root-user.md)
- [Lesson 026 - Exclude Files with `.dockerignore`](lessons/026-exclude-files-with-dockerignore.md)
- [Lesson 027 - Build, Tag, and Rebuild Images](lessons/027-build-tag-and-rebuild-images.md)
- [Lesson 028 - Create Smaller Images with Multi-Stage Builds](lessons/028-create-smaller-images-with-multi-stage-builds.md)
- [Lesson 029 - Choose Base Images and Reduce Image Size](lessons/029-choose-base-images-and-reduce-image-size.md)
- [Lesson 030 - Understand Container Filesystems and Persistence](lessons/030-understand-container-filesystems-and-persistence.md)

### Storage and networking

- [Lesson 031 - Create and Use Named Volumes](lessons/031-create-and-use-named-volumes.md)
- [Lesson 032 - Share Project Files with Bind Mounts](lessons/032-share-project-files-with-bind-mounts.md)
- [Lesson 033 - Use `tmpfs` Mounts for Temporary Data](lessons/033-use-tmpfs-mounts-for-temporary-data.md)
- [Lesson 034 - Back Up and Restore Volume Data](lessons/034-back-up-and-restore-volume-data.md)
- [Lesson 035 - Understand Container Networking Basics](lessons/035-understand-container-networking-basics.md)
- [Lesson 036 - Connect Containers with Bridge Networks](lessons/036-connect-containers-with-bridge-networks.md)
- [Lesson 037 - Publish Ports and Control Network Access](lessons/037-publish-ports-and-control-network-access.md)
- [Lesson 038 - Use Container DNS and Service Discovery](lessons/038-use-container-dns-and-service-discovery.md)
- [Lesson 039 - Create and Inspect Custom Networks](lessons/039-create-and-inspect-custom-networks.md)
- [Lesson 040 - Troubleshoot Container Networking](lessons/040-troubleshoot-container-networking.md)

### Compose and operations

- [Lesson 041 - Introduce Docker Compose](lessons/041-introduce-docker-compose.md)
- [Lesson 042 - Write a Compose File for Multiple Services](lessons/042-write-a-compose-file-for-multiple-services.md)
- [Lesson 043 - Configure Compose Services and Dependencies](lessons/043-configure-compose-services-and-dependencies.md)
- [Lesson 044 - Connect Compose Services to Networks and Volumes](lessons/044-connect-compose-services-to-networks-and-volumes.md)
- [Lesson 045 - Manage Compose Configuration and Secrets Safely](lessons/045-manage-compose-configuration-and-secrets-safely.md)
- [Lesson 046 - Add Health Checks and Restart Policies](lessons/046-add-health-checks-and-restart-policies.md)
- [Lesson 047 - Use Compose Profiles and Override Files](lessons/047-use-compose-profiles-and-override-files.md)
- [Lesson 048 - Build a Local Development Workflow with Compose](lessons/048-build-a-local-development-workflow-with-compose.md)
- [Lesson 049 - Monitor Containers with Logs, Events, and Stats](lessons/049-monitor-containers-with-logs-events-and-stats.md)
- [Lesson 050 - Set Container CPU and Memory Limits](lessons/050-set-container-cpu-and-memory-limits.md)

### Security, delivery, and troubleshooting

- [Lesson 051 - Use Docker Contexts and Remote Engines](lessons/051-use-docker-contexts-and-remote-engines.md)
- [Lesson 052 - Understand the Docker Daemon and Socket Security](lessons/052-understand-the-docker-daemon-and-socket-security.md)
- [Lesson 053 - Apply Least Privilege and Rootless Docker](lessons/053-apply-least-privilege-and-rootless-docker.md)
- [Lesson 054 - Handle Secrets and Sensitive Configuration](lessons/054-handle-secrets-and-sensitive-configuration.md)
- [Lesson 055 - Scan Images and Reduce Supply-Chain Risk](lessons/055-scan-images-and-reduce-supply-chain-risk.md)
- [Lesson 056 - Use Private Registries and Image Access Controls](lessons/056-use-private-registries-and-image-access-controls.md)
- [Lesson 057 - Test Containerized Applications](lessons/057-test-containerized-applications.md)
- [Lesson 058 - Use Docker in Continuous Integration](lessons/058-use-docker-in-continuous-integration.md)
- [Lesson 059 - Build and Publish Multi-Platform Images](lessons/059-build-and-publish-multi-platform-images.md)
- [Lesson 060 - Understand Docker Swarm and Container Orchestration](lessons/060-understand-docker-swarm-and-container-orchestration.md)
- [Lesson 061 - Understand How Docker Fits with Kubernetes](lessons/061-understand-how-docker-fits-with-kubernetes.md)
- [Lesson 062 - Troubleshoot Common Dockerfile and Container Errors](lessons/062-troubleshoot-common-dockerfile-and-container-errors.md)

### Guided projects and review

- [Lesson 063 - Build a Containerized Static Website](lessons/063-build-a-containerized-static-website.md)
- [Lesson 064 - Build a Containerized Web App with a Database](lessons/064-build-a-containerized-web-app-with-a-database.md)
- [Lesson 065 - Build a Multi-Service Compose Project](lessons/065-build-a-multi-service-compose-project.md)
- [Lesson 066 - Plan Safe Data Upgrades and Application Deployments](lessons/066-plan-safe-data-upgrades-and-application-deployments.md)
- [Lesson 067 - Practice with Solved Docker Exercises](lessons/067-practice-with-solved-docker-exercises.md)
- [Lesson 068 - Check Understanding with a Solved Docker Quiz](lessons/068-check-understanding-with-a-solved-docker-quiz.md)
- [Lesson 069 - Use the Docker Terms and Concepts Glossary](lessons/069-use-the-docker-terms-and-concepts-glossary.md)
- [Lesson 070 - Follow the Docker Syllabus and Study Plan](lessons/070-follow-the-docker-syllabus-and-study-plan.md)

## License

This repository is distributed under the MIT License. See [LICENSE](LICENSE).
