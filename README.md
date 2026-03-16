# Local PostgreSQL Database with Docker

## Overview

This project provides a Docker Compose configuration to run a local PostgreSQL database for development purposes.

The database runs inside a Docker container and uses environment variables for configuration. Data is stored in a Docker volume to ensure persistence even if the container is recreated.

## Prerequisites

Make sure the following tools are installed:

* Docker
* Docker Compose
* DBeaver (or any PostgreSQL client)

Verify Docker installation:

docker --version

docker compose version

## Project Structure

.
├── docker-compose.yml
├── .env
├── README.md
└── docs
    └── docker-learning.md

## Environment Configuration

Create a `.env` file in the root directory.

Example:

POSTGRES_USER=myuser
POSTGRES_PASSWORD=mypassword
POSTGRES_DB=mydatabase
POSTGRES_PORT=5432

These variables are used by Docker Compose to configure the PostgreSQL container.

## Start the Database

Run the following command in the project root:

docker compose up -d

This command will:

* Pull the PostgreSQL image
* Create a container
* Configure environment variables
* Create a Docker volume for data persistence

## Verify Container

Check running containers:

docker ps

You should see a container running with PostgreSQL.

## Connect to the Database

You can connect using DBeaver or any PostgreSQL client.

Connection settings:

Host: localhost
Port: 5432
Database: mydatabase
Username: myuser
Password: mypassword

Test the connection and connect.

## Stop the Database

To stop the container:

docker compose down

## Data Persistence

Database data is stored in a Docker volume.

This means data will remain available even if the container is restarted.

Example test:

1. Create a table in the database
2. Stop the container
3. Start it again

The table and data will still exist.

## Restart the Database

docker compose down
docker compose up -d

## Useful Docker Commands

Check running containers:

docker ps

View container logs:

docker logs local-postgres

Stop containers:

docker compose down

Remove containers and volumes:

docker compose down -v

## Notes

This setup allows developers to quickly start a local PostgreSQL database without installing it directly on the host system.
