# Two-Tier Flask App

A simple two-tier Flask application with a MySQL database backend.

## Project Structure

- `app.py` – Main Flask application
- `Dockerfile` – Docker configuration for Flask app
- `docker-compose.yml` – Compose file for Flask + MySQL
- `requirements.txt` – Python dependencies
- `templates/` – HTML templates
- `message.sql` – SQL file to initialize database
- `.gitignore` – Excludes `mysql-data` from Git

## Requirements

- Docker
- Docker Compose

## Run with Docker Compose

```bash
docker compose up -d
