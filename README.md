# DevOps Nginx Flask Reverse Proxy App

A production-style DevOps project demonstrating a Flask application behind an Nginx reverse proxy, integrated with PostgreSQL, containerized with Docker, orchestrated with Docker Compose, and automated with GitHub Actions.

![CI Pipeline](https://github.com/Alibras257/devops-nginx-flask-app/actions/workflows/ci.yml/badge.svg)

## Overview

This project demonstrates a more realistic DevOps architecture where:

- **Nginx** acts as a reverse proxy
- **Flask** serves the application logic
- **PostgreSQL** provides the database
- **Docker Compose** orchestrates the multi-container setup
- **GitHub Actions** automates CI testing and Docker image validation

## Tech Stack

- Python
- Flask
- PostgreSQL
- Nginx
- Docker
- Docker Compose
- GitHub Actions
- pytest
- Gunicorn

## Features

- Flask web application
- Nginx reverse proxy configuration
- PostgreSQL integration
- Dockerized setup
- Multi-container orchestration with Docker Compose
- Automated CI pipeline with GitHub Actions
- Database connectivity verification
- Health check endpoint

## Project Structure

```bash
devops-nginx-flask-app/
├── .github/
│   └── workflows/
│       └── ci.yml
├── app/
│   ├── app.py
│   ├── requirements.txt
│   └── test_app.py
├── nginx/
│   └── default.conf
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── .gitignore
└── README.md.

## Architectural Diagram

      +------------------+
      |      Client      |
      |  Browser/User    |
      +---------+--------+
                |
                v
      +------------------+
      |      Nginx       |
      |  Reverse Proxy   |
      +---------+--------+
                |
                v
      +------------------+
      |    Flask App     |
      |  Gunicorn Server |
      +---------+--------+
                |
                v
      +------------------+
      |   PostgreSQL     |
      |    Database      |
      +------------------+
