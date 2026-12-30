# Docker Notes

A beginner-friendly, hands-on course for learning Docker from the first container through image building, storage, networking, Compose, security, testing, and complete projects.

This course contains **70 chapters**. Each chapter includes clear explanations, practical examples, solved exercises, and a worked coding challenge or project. The notes use original chapter names and keep examples self-contained.

## Who these notes are for

These notes are for learners who want to package and run applications in containers. Basic command-line and web development familiarity is helpful, but the early chapters explain the Docker foundations.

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

1. Start at Chapter 001 and follow the order.
2. Type each command and change the sample names and values.
3. Attempt the exercise before reading its answer.
4. Complete each coding challenge and compare it with the worked solution.
5. Use disposable data for databases, mounts, and deployment practice.
6. Finish with the guided projects, solved quiz, glossary, and study plan.

## Chapters

### Foundations and container basics

- [Chapter 001 - Start the Docker Learning Roadmap](notes/001-start-the-docker-learning-roadmap.md)
- [Chapter 002 - Understand Containers, Images, and Registries](notes/002-understand-containers-images-and-registries.md)
- [Chapter 003 - Compare Containers and Virtual Machines](notes/003-compare-containers-and-virtual-machines.md)
- [Chapter 004 - Understand Docker Architecture and Components](notes/004-understand-docker-architecture-and-components.md)
- [Chapter 005 - Choose a Docker Installation for Your System](notes/005-choose-a-docker-installation-for-your-system.md)
- [Chapter 006 - Install Docker and Verify the Setup](notes/006-install-docker-and-verify-the-setup.md)
- [Chapter 007 - Use the Docker Command Line](notes/007-use-the-docker-command-line.md)
- [Chapter 008 - Run Your First Container](notes/008-run-your-first-container.md)
- [Chapter 009 - Understand Container Lifecycle and State](notes/009-understand-container-lifecycle-and-state.md)
- [Chapter 010 - Name, Inspect, and Explore Containers](notes/010-name-inspect-and-explore-containers.md)

### Ports, commands, images, and registries

- [Chapter 011 - Publish Container Ports and Test Apps](notes/011-publish-container-ports-and-test-apps.md)
- [Chapter 012 - Pass Environment Variables to Containers](notes/012-pass-environment-variables-to-containers.md)
- [Chapter 013 - Read Container Logs and Run Commands Inside](notes/013-read-container-logs-and-run-commands-inside.md)
- [Chapter 014 - Start, Stop, Restart, and Remove Containers](notes/014-start-stop-restart-and-remove-containers.md)
- [Chapter 015 - Clean Up Unused Containers, Images, and Resources](notes/015-clean-up-unused-containers-images-and-resources.md)
- [Chapter 016 - Find, Pull, and Tag Container Images](notes/016-find-pull-and-tag-container-images.md)
- [Chapter 017 - Push Images to a Container Registry](notes/017-push-images-to-a-container-registry.md)
- [Chapter 018 - Understand Image Layers and Build Cache](notes/018-understand-image-layers-and-build-cache.md)
- [Chapter 019 - Write Your First Dockerfile](notes/019-write-your-first-dockerfile.md)
- [Chapter 020 - Choose a Base Image with `FROM`](notes/020-choose-a-base-image-with-from.md)

### Dockerfiles and image design

- [Chapter 021 - Use `RUN` and `WORKDIR` to Prepare an Image](notes/021-use-run-and-workdir-to-prepare-an-image.md)
- [Chapter 022 - Copy and Add Files to an Image](notes/022-copy-and-add-files-to-an-image.md)
- [Chapter 023 - Configure `CMD` and `ENTRYPOINT`](notes/023-configure-cmd-and-entrypoint.md)
- [Chapter 024 - Use `ARG` and `ENV` for Build and Runtime Settings](notes/024-use-arg-and-env-for-build-and-runtime-settings.md)
- [Chapter 025 - Document Ports and Run as a Non-Root User](notes/025-document-ports-and-run-as-a-non-root-user.md)
- [Chapter 026 - Exclude Files with `.dockerignore`](notes/026-exclude-files-with-dockerignore.md)
- [Chapter 027 - Build, Tag, and Rebuild Images](notes/027-build-tag-and-rebuild-images.md)
- [Chapter 028 - Create Smaller Images with Multi-Stage Builds](notes/028-create-smaller-images-with-multi-stage-builds.md)
- [Chapter 029 - Choose Base Images and Reduce Image Size](notes/029-choose-base-images-and-reduce-image-size.md)
- [Chapter 030 - Understand Container Filesystems and Persistence](notes/030-understand-container-filesystems-and-persistence.md)

### Storage and networking

- [Chapter 031 - Create and Use Named Volumes](notes/031-create-and-use-named-volumes.md)
- [Chapter 032 - Share Project Files with Bind Mounts](notes/032-share-project-files-with-bind-mounts.md)
- [Chapter 033 - Use `tmpfs` Mounts for Temporary Data](notes/033-use-tmpfs-mounts-for-temporary-data.md)
- [Chapter 034 - Back Up and Restore Volume Data](notes/034-back-up-and-restore-volume-data.md)
- [Chapter 035 - Understand Container Networking Basics](notes/035-understand-container-networking-basics.md)
- [Chapter 036 - Connect Containers with Bridge Networks](notes/036-connect-containers-with-bridge-networks.md)
- [Chapter 037 - Publish Ports and Control Network Access](notes/037-publish-ports-and-control-network-access.md)
- [Chapter 038 - Use Container DNS and Service Discovery](notes/038-use-container-dns-and-service-discovery.md)
- [Chapter 039 - Create and Inspect Custom Networks](notes/039-create-and-inspect-custom-networks.md)
- [Chapter 040 - Troubleshoot Container Networking](notes/040-troubleshoot-container-networking.md)

### Compose and operations

- [Chapter 041 - Introduce Docker Compose](notes/041-introduce-docker-compose.md)
- [Chapter 042 - Write a Compose File for Multiple Services](notes/042-write-a-compose-file-for-multiple-services.md)
- [Chapter 043 - Configure Compose Services and Dependencies](notes/043-configure-compose-services-and-dependencies.md)
- [Chapter 044 - Connect Compose Services to Networks and Volumes](notes/044-connect-compose-services-to-networks-and-volumes.md)
- [Chapter 045 - Manage Compose Configuration and Secrets Safely](notes/045-manage-compose-configuration-and-secrets-safely.md)
- [Chapter 046 - Add Health Checks and Restart Policies](notes/046-add-health-checks-and-restart-policies.md)
- [Chapter 047 - Use Compose Profiles and Override Files](notes/047-use-compose-profiles-and-override-files.md)
- [Chapter 048 - Build a Local Development Workflow with Compose](notes/048-build-a-local-development-workflow-with-compose.md)
- [Chapter 049 - Monitor Containers with Logs, Events, and Stats](notes/049-monitor-containers-with-logs-events-and-stats.md)
- [Chapter 050 - Set Container CPU and Memory Limits](notes/050-set-container-cpu-and-memory-limits.md)

### Security, delivery, and troubleshooting

- [Chapter 051 - Use Docker Contexts and Remote Engines](notes/051-use-docker-contexts-and-remote-engines.md)
- [Chapter 052 - Understand the Docker Daemon and Socket Security](notes/052-understand-the-docker-daemon-and-socket-security.md)
- [Chapter 053 - Apply Least Privilege and Rootless Docker](notes/053-apply-least-privilege-and-rootless-docker.md)
- [Chapter 054 - Handle Secrets and Sensitive Configuration](notes/054-handle-secrets-and-sensitive-configuration.md)
- [Chapter 055 - Scan Images and Reduce Supply-Chain Risk](notes/055-scan-images-and-reduce-supply-chain-risk.md)
- [Chapter 056 - Use Private Registries and Image Access Controls](notes/056-use-private-registries-and-image-access-controls.md)
- [Chapter 057 - Test Containerized Applications](notes/057-test-containerized-applications.md)
- [Chapter 058 - Use Docker in Continuous Integration](notes/058-use-docker-in-continuous-integration.md)
- [Chapter 059 - Build and Publish Multi-Platform Images](notes/059-build-and-publish-multi-platform-images.md)
- [Chapter 060 - Understand Docker Swarm and Container Orchestration](notes/060-understand-docker-swarm-and-container-orchestration.md)
- [Chapter 061 - Understand How Docker Fits with Kubernetes](notes/061-understand-how-docker-fits-with-kubernetes.md)
- [Chapter 062 - Troubleshoot Common Dockerfile and Container Errors](notes/062-troubleshoot-common-dockerfile-and-container-errors.md)

### Guided projects and review

- [Chapter 063 - Build a Containerized Static Website](notes/063-build-a-containerized-static-website.md)
- [Chapter 064 - Build a Containerized Web App with a Database](notes/064-build-a-containerized-web-app-with-a-database.md)
- [Chapter 065 - Build a Multi-Service Compose Project](notes/065-build-a-multi-service-compose-project.md)
- [Chapter 066 - Plan Safe Data Upgrades and Application Deployments](notes/066-plan-safe-data-upgrades-and-application-deployments.md)
- [Chapter 067 - Practice with Solved Docker Exercises](notes/067-practice-with-solved-docker-exercises.md)
- [Chapter 068 - Check Understanding with a Solved Docker Quiz](notes/068-check-understanding-with-a-solved-docker-quiz.md)
- [Chapter 069 - Use the Docker Terms and Concepts Glossary](notes/069-use-the-docker-terms-and-concepts-glossary.md)
- [Chapter 070 - Follow the Docker Syllabus and Study Plan](notes/070-follow-the-docker-syllabus-and-study-plan.md)

## License

This repository is distributed under the MIT License. See [LICENSE](LICENSE).
