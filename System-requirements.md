
## Must have
- Upload Python scripts
- Create experiments from set of scripts
- Share scripts/experiments with other users in the system Run experiments on server
- Provide template to allow easy running on the server Front-end web UI
- Delete scripts/experiments, also while running
- Support for multiple users
- Dependency management
- Python 3
- Git integration: When creating an experiment, automatically create Git repo with all dependencies included and template added. Push and pull, server checks out latest master branch. Allows for updating scripts and version management.

## Should have
- Support for R
- Security measures: restrict access of running code Run script/experiments offline first

## Could have
- Social features: experiment comments, sharing results, ...? NetID authentication
- Docker image
- Git management through e.g. GitLab

## Won’t have
- Python 2 support