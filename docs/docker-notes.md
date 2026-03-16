# Docker Learning Notes

## 1. What is Docker
Docker is a container platform that allows packaging applications along with all their dependencies into isolated containers.  
Containers are lightweight, fast to start, and consistent across environments.

## 2. Containers vs Virtual Machines
- **Containers** share the host OS kernel.
- **Virtual Machines (VMs)** run a full OS inside the VM.  
  **Advantage:** Containers are lighter and start faster.

## 3. Docker Compose
Docker Compose allows defining multi-container applications using a YAML file.  
Benefits:
- Declarative configuration of services
- Single command to start all services (`docker compose up -d`)
- Easy environment management

## 4. Environment Variables
Sensitive or configurable data like database username, password, or port should be stored in a `.env` file.  
Docker Compose can read these variables automatically.

## 5. Docker Volumes
Volumes allow data to persist even if the container is removed or recreated.  
Example: PostgreSQL stores database files in a volume to keep data safe.

## 6. Practical Learnings from this Task
- Created a Docker Compose manifest for PostgreSQL
- Configured `.env` for credentials and port
- Verified volume persistence
- Connected from DBeaver using localhost
- Documented workflow in README

# Docker Learning Notes

**Summary:**
Learned to run PostgreSQL in a Docker container using Docker Compose with `.env` configuration and persistent volumes. Verified local connection using DBeaver and documented instructions in README.