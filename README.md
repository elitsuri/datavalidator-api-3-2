# datavalidator-api-3

> DataValidator API 3: Schema validation and data quality API for ETL pipelines

## ✨ Features
- JWT authentication with access + refresh tokens
- Role-based access control (admin/user)
- Full CRUD with pagination, search, and filtering
- Premium responsive UI with dark/light mode
- Real-time validation and error handling
- Docker Compose for one-command startup
- Comprehensive README with API documentation
- Database migrations with Alembic/Flyway

## 🧰 Tech Stack
Spring Boot, Java, PostgreSQL, Docker

## 🏗️ Architecture
Three-tier architecture: Spring Boot, Java backend, native frontend, PostgreSQL database. Containerized with Docker.

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/datavalidator-api-3
cd datavalidator-api-3

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
