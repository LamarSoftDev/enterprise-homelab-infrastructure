# Enterprise Home Lab & Self-Hosted DevOps Platform 🖥️

Production self-hosted infrastructure running on **Ubuntu Server (`lamar-ubuntu-se`)**, orchestrated via **Docker** and **Portainer CE**. The platform integrates zero-trust remote access, centralized Single Sign-On (SSO), local DNS, self-hosted Git with CI/CD runners, static code analysis, multi-language development sandboxes, and real-time observability.

## Architecture Overview

- **Reverse Proxy, DNS & Remote Access:** Internal subdomain routing and SSL termination via **Nginx Proxy Manager**, local DNS and ad-blocking via **Pi-hole**, and encrypted mesh VPN remote access via **Tailscale**.
- **Identity & Secret Management:** Centralized SSO and forward authentication powered by **Authentik** (`postgres` + `redis` + `server` + `worker`), paired with self-hosted credential management via **Vaultwarden**.
- **DevOps, CI/CD & Code Quality:** Self-hosted Git server (**Gitea**) integrated with automated CI/CD pipelines (**Gitea Act Runner**) and static code quality/security analysis (**SonarQube Community**).
- **Development Environments & API Tooling:** Browser-based IDE (**code-server**), isolated runtime sandboxes (**Python 3.12 Flask**, **Node.js 22**, **Java 21 Temurin**, and a full **LAMP stack** with PHP 8.3, MariaDB 11, and phpMyAdmin), self-hosted API client (**Yaade**), and **IT-Tools**.
- **Observability, Ops & Knowledge Base:** Service uptime monitoring via **Uptime Kuma**, live container log streaming via **Dozzle**, unified dashboard via **Homepage**, web file management via **FileBrowser**, and internal technical documentation via **BookStack**.

## Repository Structure

```text
enterprise-homelab-infrastructure/
├── compose/
│   ├── networking/               # Nginx Proxy Manager, Pi-hole DNS
│   ├── identity-security/        # Authentik SSO stack, Vaultwarden
│   ├── devops-cicd/              # Gitea, Gitea Act Runner, SonarQube
│   ├── dev-environments/         # code-server, LAMP stack, multi-language dev runtimes, Yaade
│   ├── observability-ops/        # Portainer, Uptime Kuma, Dozzle, Homepage, FileBrowser, IT-Tools
│   └── knowledge-productivity/   # BookStack Wiki + MariaDB
├── scripts/                      # Wake-on-LAN & host maintenance scripts
├── docs/
│   ├── architecture/             # Network topology & reverse-proxy diagrams
│   └── screenshots/              # Homepage, Portainer, Authentik & Uptime Kuma UI screenshots
├── .env.example                  # Sanitized environment variable template
└── README.md
```

## Deployed Service Inventory

| Domain | Services / Containers | Port(s) | Purpose |
| :--- | :--- | :--- | :--- |
| **Networking & Edge** | `nginx-proxy-manager`, `pihole` | `80`, `443`, `81`, `53`, `8080` | Reverse proxy, SSL termination, and local network DNS |
| **Identity & Security** | `authentik-server`, `authentik-worker`, `authentik-db`, `authentik-redis`, `vaultwarden` | `9000`, `9444`, `3050` | Enterprise SSO authentication and encrypted vault management |
| **DevOps & CI/CD** | `gitea`, `gitea-runner`, `sonarqube`, `sonarqube-db` | `3005`, `2222`, `9001` | Private Git hosting, automated CI/CD builds, and static code analysis |
| **Dev Runtimes & Tools** | `code-server`, `lamp-web`, `lamp-db`, `lamp-phpmyadmin`, `dev-python-flask`, `dev-node-app`, `dev-java-app`, `yaade`, `it-tools` | `8443`, `8085`, `8086`, `5005`, `3015`, `8087`, `3040` | Cloud IDE, LAMP stack, isolated Python/Node/Java test containers, and API testing |
| **Operations & Docs** | `portainer`, `uptime-kuma`, `dozzle`, `homepage`, `filebrowser`, `bookstack`, `bookstack-db` | `9443`, `3030`, `3045`, `3035`, `3055`, `6875` | Container orchestration, uptime checks, live log viewer, dashboard, and documentation wiki |

## Quick Start (Sanitized Stack Deployment)

1. **Clone the repository**
   ```bash
   git clone [https://github.com/LamarSoftDev/enterprise-homelab-infrastructure.git](https://github.com/LamarSoftDev/enterprise-homelab-infrastructure.git)
   cd enterprise-homelab-infrastructure
   ```

2. **Configure environment variables**
   ```bash
   cp .env.example .env
   ```
   Update `.env` with secure credentials and local domain configuration.

3. **Create the shared reverse-proxy Docker network**
   ```bash
   docker network create proxy_net
   ```

4. **Deploy individual stacks via Docker Compose or Portainer**
   ```bash
   docker compose -f compose/networking/docker-compose.yml up -d
   docker compose -f compose/identity-security/docker-compose.yml up -d
   docker compose -f compose/devops-cicd/docker-compose.yml up -d
   docker compose -f compose/dev-environments/docker-compose.yml up -d
   docker compose -f compose/observability-ops/docker-compose.yml up -d
   docker compose -f compose/knowledge-productivity/docker-compose.yml up -d
   ```

## Author

**Greg Lamar**  
Software Engineer | IT Support Specialist  
- GitHub: [@LamarSoftDev](https://github.com/LamarSoftDev)
- LinkedIn: [linkedin.com/in/lamarjr11](https://linkedin.com/in/lamarjr11)
