# Getting Started - Money Manager

This guide walks you through setting up the Money Manager project from scratch after forking/cloning the repository.

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Clone the Repository](#2-clone-the-repository)
3. [Backend Setup](#3-backend-setup)
   - [Option A: Docker Compose (Recommended)](#option-a-docker-compose-recommended)
   - [Option B: Run Services Locally](#option-b-run-services-locally)
4. [Frontend Setup](#4-frontend-setup)
5. [Verify Everything Works](#5-verify-everything-works)
6. [Environment Configuration](#6-environment-configuration)
7. [Troubleshooting](#7-troubleshooting)

---

## 1. Prerequisites

Install the following before proceeding:

| Tool | Minimum Version | Check Command | Install Guide |
|------|----------------|---------------|---------------|
| Java JDK | 21 | `java -version` | [Adoptium](https://adoptium.net/) |
| Maven | 3.9+ | `mvn -version` | [Maven](https://maven.apache.org/install.html) or `brew install maven` |
| Node.js | 18+ | `node -v` | [Node.js](https://nodejs.org/) |
| npm | 9+ | `npm -v` | Comes with Node.js |
| Docker | 24+ | `docker -v` | [Docker Desktop](https://www.docker.com/products/docker-desktop/) |
| Docker Compose | v2+ | `docker compose version` | Included with Docker Desktop |
| Git | 2.30+ | `git --version` | [Git](https://git-scm.com/) |

**Optional** (only for local AI service development):

| Tool | Version | Check Command |
|------|---------|---------------|
| Python | 3.10+ | `python3 --version` |
| pip | Latest | `pip3 --version` |

---

## 2. Clone the Repository

```bash
git clone <repository-url>
cd Project
```

The repository has this structure:

```
Project/
├── Money-Manager-Backend/    # All microservices + Docker Compose
├── Money-Manager-Frontend/   # React microfrontend monorepo
└── docs/                     # Documentation
```

---

## 3. Backend Setup

### Option A: Docker Compose (Recommended)

This is the easiest way to get everything running. Docker Compose will start MySQL, RabbitMQ, and all 10 microservices.

#### Step 1: Configure Environment Variables

```bash
cd Money-Manager-Backend
```

Edit the `.env` file with your settings:

```env
# Database
MYSQL_DB_NAME=money_manager
MYSQL_ROOT_PASSWORD=root
MYSQL_DB_USERNAME=appuser
MYSQL_DB_PASSWORD=apppass
MYSQL_HOST=mysql
MYSQL_PORT=3306

# RabbitMQ
RABBITMQ_HOST=rabbitmq
RABBITMQ_PORT=5672
RABBITMQ_USERNAME=guest
RABBITMQ_PASSWORD=guest

# SMTP (Brevo / Sendinblue / Gmail SMTP)
SMTP_USERNAME=your-smtp-username
SMTP_PASSWORD=your-smtp-password
SMTP_FROM=your-email@example.com

# JWT
JWT_SECRET=your-256-bit-secret-key-here
JWT_EXPIRATION=36000000
```

> **Note:** For SMTP, you can use [Brevo](https://www.brevo.com/) (free tier) or any SMTP provider. The activation email feature won't work without valid SMTP credentials, but the app remains functional.

#### Step 2: Build the Shared Library

The `common-lib` must be installed into your local Maven repository first, since all Java services depend on it:

```bash
cd common-lib
mvn clean install -DskipTests
cd ..
```

#### Step 3: Build All Java Microservices

Each service needs to be packaged into a JAR before Docker can use it:

```bash
for service in api-gateway auth-service transaction-service planning-service \
               investment-service banking-service analytics-service \
               notification-service email-service; do
  echo "Building $service..."
  cd $service
  mvn clean package -DskipTests
  cd ..
done
```

Or build them individually:

```bash
cd auth-service && mvn clean package -DskipTests && cd ..
cd transaction-service && mvn clean package -DskipTests && cd ..
# ... repeat for each service
```

#### Step 4: Start Docker Compose

```bash
docker compose up -d --build
```

This starts:
- **MySQL 8.4** on port 3307 (mapped from 3306 inside container)
- **RabbitMQ 3** on ports 5672 (AMQP) and 15672 (Management UI)
- **9 Java microservices** on ports 8080–8089
- **1 Python AI service** on port 8087

#### Step 5: Verify Services

Wait ~30 seconds for all services to start, then check:

```bash
# Check all containers are running
docker compose ps

# Health check all services
for port in 8080 8081 8082 8083 8084 8085 8086 8088 8089; do
  echo "Port $port: $(curl -s -o /dev/null -w '%{http_code}' http://localhost:$port/api/health 2>/dev/null)"
done
echo "Port 8087: $(curl -s -o /dev/null -w '%{http_code}' http://localhost:8087/health 2>/dev/null)"
```

All should return `200`.

#### Useful Docker Commands

```bash
# View logs for a specific service
docker compose logs auth-service -f

# Restart a single service
docker compose restart auth-service

# Stop everything
docker compose down

# Stop and remove volumes (clears database)
docker compose down -v

# Rebuild and restart a specific service
docker compose up -d --build auth-service
```

---

### Option B: Run Services Locally

If you prefer running services directly on your machine (useful for development/debugging):

#### Step 1: Start Infrastructure

You still need MySQL and RabbitMQ. Start just the infrastructure via Docker:

```bash
cd Money-Manager-Backend
docker compose up -d mysql rabbitmq
```

Wait until both are healthy:

```bash
docker compose ps
```

#### Step 2: Update Environment for Local

When running services locally, set `MYSQL_HOST=localhost` and `RABBITMQ_HOST=localhost` in each service's `application.properties` or via environment variables.

The default `application.properties` files already use fallback values:
- `${MYSQL_HOST:localhost}` — defaults to `localhost` when env var isn't set
- `${RABBITMQ_HOST:localhost}` — defaults to `localhost` when env var isn't set

#### Step 3: Build and Install common-lib

```bash
cd common-lib
mvn clean install -DskipTests
```

#### Step 4: Run Each Service

Open a terminal for each service:

```bash
# Terminal 1 — Auth Service
cd auth-service
mvn spring-boot:run

# Terminal 2 — Transaction Service
cd transaction-service
mvn spring-boot:run

# Terminal 3 — Planning Service
cd planning-service
mvn spring-boot:run

# ... and so on for each service
```

**Service startup order:**
1. `auth-service` (port 8081) — Start first, other services depend on profile data
2. `transaction-service` (port 8082)
3. `planning-service` (port 8083)
4. `investment-service` (port 8084)
5. `analytics-service` (port 8086)
6. `email-service` (port 8089) — Needs RabbitMQ
7. `banking-service` (port 8085)
8. `notification-service` (port 8088)
9. `api-gateway` (port 8080) — Start last, routes to all other services

For the AI service (Python):

```bash
cd ai-service
python3 -m venv venv
source venv/bin/activate    # On Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8087 --reload
```

---

## 4. Frontend Setup

#### Step 1: Install Dependencies

```bash
cd Money-Manager-Frontend
npm install
```

This installs dependencies for all workspace packages automatically.

#### Step 2: Configure Environment

Edit `packages/shell-app/.env`:

```env
VITE_API_BASE_URL=http://localhost:8080/api/v1
VITE_CLOUDINARY_CLOUD_NAME=your-cloudinary-cloud-name
```

> **Cloudinary** is used for profile image uploads. Create a free account at [cloudinary.com](https://cloudinary.com/) and use your cloud name. The app works without it — you just won't be able to upload profile photos.

#### Step 3: Start Development Server

```bash
npm run dev --workspace=packages/shell-app
```

The frontend will be available at **http://localhost:5173**.

#### Build for Production

```bash
npm run build --workspace=packages/shell-app
```

Output goes to `packages/shell-app/dist/`.

---

## 5. Verify Everything Works

Once both backend and frontend are running:

1. Open **http://localhost:5173** in your browser
2. You should see the Money Manager landing page
3. Click **Register** to create an account
   - If SMTP is configured, you'll receive an activation email
   - If not, check the `auth-service` logs for the activation token and visit:
     `http://localhost:8080/api/v1/activate?token=<token>`
4. Log in with your credentials
5. You should see the dashboard

#### Health Check Endpoints

| Service | URL |
|---------|-----|
| API Gateway | http://localhost:8080/api/health |
| Auth | http://localhost:8081/api/health |
| Transaction | http://localhost:8082/api/health |
| Planning | http://localhost:8083/api/health |
| Investment | http://localhost:8084/api/health |
| Banking | http://localhost:8085/api/health |
| Analytics | http://localhost:8086/api/health |
| AI | http://localhost:8087/health |
| Notification | http://localhost:8088/api/health |
| Email | http://localhost:8089/api/health |
| RabbitMQ UI | http://localhost:15672 (guest/guest) |

---

## 6. Environment Configuration

### Backend (.env)

| Variable | Description | Default |
|----------|-------------|---------|
| `MYSQL_DB_NAME` | Database name | `money_manager` |
| `MYSQL_ROOT_PASSWORD` | MySQL root password | `root` |
| `MYSQL_DB_USERNAME` | App database user | `appuser` |
| `MYSQL_DB_PASSWORD` | App database password | `apppass` |
| `MYSQL_HOST` | MySQL host | `mysql` (Docker) / `localhost` (local) |
| `MYSQL_PORT` | MySQL port | `3306` |
| `RABBITMQ_HOST` | RabbitMQ host | `rabbitmq` (Docker) / `localhost` (local) |
| `RABBITMQ_PORT` | RabbitMQ port | `5672` |
| `RABBITMQ_USERNAME` | RabbitMQ user | `guest` |
| `RABBITMQ_PASSWORD` | RabbitMQ password | `guest` |
| `SMTP_USERNAME` | SMTP username | — |
| `SMTP_PASSWORD` | SMTP password | — |
| `SMTP_FROM` | Sender email address | — |
| `JWT_SECRET` | JWT signing secret (min 256-bit) | — |
| `JWT_EXPIRATION` | Token expiration in ms | `36000000` (10 hours) |

### Frontend (.env)

| Variable | Description | Default |
|----------|-------------|---------|
| `VITE_API_BASE_URL` | Backend API Gateway URL | `http://localhost:8080/api/v1` |
| `VITE_CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name for image uploads | — |

---

## 7. Troubleshooting

### Common Issues

#### "Port already in use"

```bash
# Find process using the port
lsof -i :8080
# Kill it
kill -9 <PID>
```

Or stop all Docker containers:

```bash
docker compose down
```

#### Maven build fails with "common-lib not found"

Make sure you built and installed `common-lib` first:

```bash
cd Money-Manager-Backend/common-lib
mvn clean install -DskipTests
```

#### Services fail to connect to MySQL

- Ensure MySQL container is healthy: `docker compose ps`
- Wait for the health check to pass (takes ~10-15 seconds after startup)
- Check MySQL logs: `docker compose logs mysql`

#### Frontend shows "Network Error"

- Ensure the API Gateway is running on port 8080
- Check that `VITE_API_BASE_URL` in `packages/shell-app/.env` matches the gateway URL
- Check browser console for CORS errors

#### Email activation not working

- Verify SMTP credentials in `.env`
- Check `email-service` logs: `docker compose logs email-service`
- Check `auth-service` logs for the activation token if SMTP is not configured
- You can also manually activate by querying the database:
  ```sql
  UPDATE tbl_profiles SET is_active = 1 WHERE email = 'your@email.com';
  ```

#### Docker Compose hangs on startup

- Ensure Docker Desktop is running
- Check available disk space and memory
- Try removing old containers/images:
  ```bash
  docker compose down -v
  docker system prune -f
  docker compose up -d --build
  ```

#### "Lombok not found" compilation errors

Ensure your IDE has Lombok plugin installed:
- **IntelliJ IDEA**: Settings > Plugins > Search "Lombok" > Install
- **VS Code**: Install "Lombok Annotations Support" extension
- Enable annotation processing: Settings > Build > Compiler > Annotation Processors > Enable

#### Running Automated Smoke Tests

After starting all services, run the smoke test script to verify everything:

```bash
cd Money-Manager-Backend
bash scripts/smoke-test.sh
```

This validates health endpoints, registration, and (if a valid token is obtained) all service endpoints.

### Getting Help

1. Check the service logs: `docker compose logs <service-name>`
2. Check the [architecture documentation](architecture-restructuring.md)
3. Verify all health endpoints are returning `200`
4. Ensure all environment variables are correctly set

---

## Development Workflow

### Adding a New Feature to an Existing Service

1. Make code changes in the service's `src/` directory
2. Rebuild: `cd <service> && mvn clean package -DskipTests`
3. Redeploy: `docker compose up -d --build <service-name>`

### Adding a New Frontend Page

1. Add the page component in the appropriate MFE package (`packages/mfe-*`)
2. Export it from the MFE's `src/index.js`
3. Add the route in `packages/shell-app/src/App.jsx`
4. Import shared components from `@mm/shared`

### Adding a New Microservice

1. Create a new Maven module under `Money-Manager-Backend/`
2. Add `common-lib` as a dependency in `pom.xml`
3. Add the module to the root `pom.xml` modules list
4. Add the service to `docker-compose.yml`
5. Add the route to `api-gateway/src/main/resources/application.yml`

---

## Database Access

To directly access the MySQL database:

```bash
# Via Docker
docker exec -it mysql-money-manager mysql -u appuser -papppass money_manager

# Via local MySQL client (port 3307)
mysql -h 127.0.0.1 -P 3307 -u appuser -papppass money_manager
```

## RabbitMQ Management

Access the RabbitMQ management console at **http://localhost:15672** with credentials `guest`/`guest` to monitor queues and messages.
