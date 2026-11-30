# Multi-Tier Monitoring Application

A containerized web application deployed on AWS EC2 using Docker Compose, with infrastructure and container monitoring through Prometheus, Grafana, Node Exporter, and cAdvisor.

This project demonstrates practical Cloud and DevOps skills, including Linux server administration, containerization, reverse proxy configuration, monitoring, CI automation, operational diagnostics, and database backup and recovery.

## Architecture

```mermaid
flowchart TB
    User[User / Browser] --> Nginx[Nginx Reverse Proxy :80]

    Nginx --> Frontend[Frontend Container]
    Nginx --> Backend[Flask Backend API :5000]
    Backend --> DB[(PostgreSQL Database)]

    subgraph Monitoring
        Prometheus[Prometheus :9090]
        NodeExporter[Node Exporter :9100]
        CAdvisor[cAdvisor :8080]
        Grafana[Grafana :3000]

        Prometheus --> NodeExporter
        Prometheus --> CAdvisor
        Grafana --> Prometheus
    end
```

## Technology Stack

| Area | Technology |
|---|---|
| Cloud infrastructure | AWS EC2 |
| Operating system | Ubuntu Server 24.04 LTS |
| Containerization | Docker, Docker Compose |
| Reverse proxy | Nginx |
| Backend | Python, Flask |
| Database | PostgreSQL |
| Infrastructure monitoring | Prometheus, Node Exporter |
| Container monitoring | cAdvisor |
| Dashboards | Grafana |
| CI | GitHub Actions |
| Scripting | Bash |
| Version control | Git, GitHub |

## Key Features

### Application and Infrastructure
- Multi-container application managed with Docker Compose.
- Nginx reverse proxy routes requests to the frontend and backend API.
- Flask backend connected to PostgreSQL.
- Persistent Docker volumes for database and monitoring data.
- Container health checks and restart policies.

### Monitoring and Observability
- Prometheus collects metrics at 30-second intervals.
- Node Exporter exposes host-level system metrics.
- cAdvisor provides container-level metrics.
- Grafana dashboards visualize infrastructure and container performance.
- Prometheus data retention is configured for 7 days, with a 512 MB storage limit.

### Reliability and Operations
- Docker JSON-file logging with rotation configured to 10 MB per file and 3 files per container.
- Resource limits configured for monitoring services.
- Bash scripts for system resource checks and container health diagnostics.
- PostgreSQL backup and restore tested using a separate test database.

### Continuous Integration
- GitHub Actions workflow validates the Docker Compose configuration.
- Backend and frontend Docker images are built in the CI pipeline.
- Workflow triggers on pushes and pull requests targeting `main` and `day1-stability`.
- CI uses temporary database credentials and does not require production secrets.
- No automatic production deployment or image publishing is configured.

## Deployment Environment

The application was deployed on:

- AWS EC2
- Ubuntu Server 24.04 LTS
- Instance type: `t3.small`
- 2 vCPUs and 2 GiB RAM
- 12 GiB gp3 storage
- AWS region: `us-east-1`

The application is served through Nginx on port 80.

Prometheus and Grafana are bound to localhost on the EC2 instance rather than exposed publicly.

## Run Locally

### Prerequisites

- Linux, macOS, or Windows with Docker Desktop
- Docker Engine
- Docker Compose plugin
- Git

### 1. Clone the repository

```bash
git clone https://github.com/disharajput2905/multi-tier-monitoring-app.git
cd multi-tier-monitoring-app
```

### 2. Configure environment variables

Create a `.env` file in the project root:

```env
DB_HOST=db
DB_NAME=your_database
DB_USER=your_user
DB_PASSWORD=replace_with_a_strong_password
```

Use your own strong database password. Do not commit the `.env` file.

### 3. Validate the Compose configuration

```bash
docker compose config -q
```

### 4. Build and start the application

```bash
docker compose up -d --build
```

### 5. Check container status

```bash
docker compose ps
```

### 6. Access the application

Open:

```text
http://localhost
```

Check the backend health endpoint:

```text
http://localhost/api/health
```

## Monitoring Access

The monitoring services are bound to localhost for security.

For a local deployment, use:

| Service | Address |
|---|---|
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |

For an EC2 deployment, create an SSH tunnel from your local machine:

```bash
ssh -i <your-key.pem> \
  -L 3000:127.0.0.1:3000 \
  -L 9090:127.0.0.1:9090 \
  <EC2_USER>@<EC2_PUBLIC_IP>
```

Then open the local Grafana or Prometheus address in your browser.

## Operational Scripts

The repository includes scripts for basic system and application diagnostics.

Run system resource checks:

```bash
./scripts/system-check.sh
```

Run container and API health checks:

```bash
./scripts/container-health.sh
```

These scripts help inspect system resources, container status, Compose configuration, and API health.

## Backup and Recovery

PostgreSQL backup and recovery were tested as part of the project.

The process included:

1. Creating a PostgreSQL database dump.
2. Preserving the production database and its Docker volume.
3. Restoring the dump into a separate test database.
4. Verifying the restored table and records.

The backup and restore procedure was performed manually. Automated scheduled or off-instance backups are not currently configured.

## Security Considerations

- Database credentials are stored in a local `.env` file.
- `.env` and backup files are excluded through `.gitignore`.
- GitHub Actions uses temporary credentials rather than production secrets.
- CI workflow permissions are restricted to `contents: read`.
- Prometheus and Grafana are not exposed directly to the public internet.
- cAdvisor requires privileged access and host-level mounts to collect container metrics; this is an important security trade-off.

## Project Documentation

Detailed implementation notes are available in the `documentation/` directory:

| Document | Description |
|---|---|
| [Day 1 — Infrastructure](documentation/DAY-1-INFRASTRUCTURE.md) | Application and Docker Compose setup |
| [Day 2 — AWS Deployment](documentation/DAY-2-AWS-DEPLOYMENT.md) | EC2 deployment |
| [Day 3 — Security](documentation/DAY-3-SECURITY.md) | Server and application security |
| [Day 4 — Prometheus](documentation/DAY-4-PROMETHEUS.md) | Metrics collection |
| [Day 5 — Grafana](documentation/DAY-5-GRAFANA.md) | Monitoring dashboards |
| [Day 6 — cAdvisor](documentation/DAY-6-CADVISOR.md) | Container monitoring |
| [Day 7 — Logging](documentation/DAY-7-LOGGING.md) | Log rotation and diagnostics |
| [Day 8 — GitHub Actions](documentation/DAY-8-GITHUB-ACTIONS.md) | CI pipeline |
| [Day 9 — Backup and Recovery](documentation/DAY-9-BACKUP-RECOVERY.md) | PostgreSQL backup and restore testing |

## Future Improvements

- Automate database backups and add off-instance backup storage.
- Add alerting for infrastructure and container health.
- Improve deployment automation.
- Add application-level monitoring and more detailed dashboards.

## Author

**Disha Rajput**

GitHub: [disharajput2905](https://github.com/disharajput2905)

This project was built as a hands-on Cloud and DevOps portfolio project, focusing on practical infrastructure deployment, monitoring, reliability, and automation.
