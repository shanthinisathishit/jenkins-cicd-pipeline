# Jenkins CI/CD Pipeline (Declarative)

Sample declarative Jenkins pipeline for a Python application: checkout → lint → test → Docker build → (example) deploy stage with manual approval.

> Portfolio/sample project. Adapt agent labels, registry and deploy steps to your environment. No credentials are included — use Jenkins Credentials store / IAM roles.

## Pipeline stages
1. **Checkout** — `checkout scm`
2. **Lint** — flake8
3. **Test** — pytest with JUnit report publishing
4. **Docker Build** — image tagged with build number
5. **Deploy (example)** — manual `input` approval gate, then placeholder deploy command

## Requirements
- Jenkins with Docker available on the agent
- Python 3.12 on the agent (or use a Docker agent image)

## Skills demonstrated
Jenkins declarative pipelines, CI/CD stages, test reporting, Docker builds, approval gates.
