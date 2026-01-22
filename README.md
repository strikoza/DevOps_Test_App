# Mini On-Prem DevOps Test Setup

## 1. What this setup solves

This repository demonstrates a minimal "on-prem style" deployment of a small web application using Docker and Ansible. It automates the provisioning and deployment of a static web application exposed on port 8080, simulating how infrastructure as code and simple CI/CD could be used in a real engineering team.

## 2. Repository structure

- `app/`
  - `Dockerfile` - builds a small Nginx-based image that serves a static HTML page.
  - `index.html` - static content for the web application.
- `ansible/`
  - `inventory` - Ansible inventory that targets `localhost`.
  - `site.yml` - Playbook that installs Docker (if needed), builds the image, runs the container, and performs a basic health check.
- `.gitlab-ci.yml` - GitLab CI pipeline that builds, tests, and deploys the application.
- `README.md` - this document.

## 3. How to run locally

### Prerequisites

- Linux host (or WSL / VM) with:
  - Python 3 and `pip`
  - Ansible
  - Docker Engine

### Steps

1. Clone the repository:

   ```bash
   git clone https://github.com/strikoza/DevOps_Test_App.git
   cd DevOps_Test_App
   ```

2. Ensure Docker is installed and the daemon is running.

3. Install required Ansible collection:

   ```bash
   ansible-galaxy collection install community.docker
   ```

4. Run the Ansible playbook:

   ```bash
   ansible-playbook -i ansible/inventory ansible/site.yml
   ```

5. Open the application URL in your browser:

   http://localhost:8080

If the playbook finishes successfully, it will also perform a simple HTTP health check against the application endpoint.

## 4. CI/CD pipeline overview

### The .gitlab-ci.yml file defines three stages:

- build
   - Uses Docker-in-Docker to build the application image from the app/ directory.
- test
   - Starts a temporary container from the built image.
   - Uses curl to perform a basic HTTP check against the running container.
- deploy
   - Installs Ansible and the community.docker collection inside the CI job.
   - Runs the ansible/site.yml playbook to deploy the application.
   - Marked as manual to simulate a controlled deployment step.

This pipeline is intentionally simple but shows how GitLab CI can be used to build, test, and deploy a containerized application via infrastructure automation.

## 5. How it could be extended

### Possible extensions:

- Scaling and multiple apps
   - Parameterize the playbook further to deploy multiple containers.
   - Introduce a reverse proxy (nginx, Traefik, or Caddy) to route traffic to different services.
- Monitoring and observability
   - Add Prometheus node exporter or container metrics.
   - Integrate basic logging stack (e.g., ELK, Loki + Grafana).
- Secrets management
   - Use environment variables loaded from a `.env` file.
   - Integrate with a secrets manager (e.g., HashiCorp Vault) for real environments.
- Environments
   - Introduce staging/production inventory files with different variables.
   - Add GitLab CI environment definitions (e.g., `staging`, `production`).
