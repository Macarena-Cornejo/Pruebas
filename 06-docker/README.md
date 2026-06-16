# 06 · DOCKER — Contenedores y docker-compose

## Día 9 · 5 horas

### Objetivo del día
Aprender los fundamentos de Docker, escribir un `Dockerfile` para cada microservicio, y orquestarlos todos con un único `docker-compose.yml` para ejecutar el entorno completo localmente con un solo comando.

---

## Contenidos

| # | Ejercicio | Tiempo estimado |
|---|-----------|-----------------|
| 1 | Conceptos fundamentales de Docker | 1h 30min |
| 2 | Dockerfile para cada microservicio | 1h 30min |
| 3 | docker-compose.yml para todos los servicios | 1h 30min |
| 4 | Prueba del entorno dockerizado completo | 0h 30min |

---

## Ejercicio 1 · Conceptos fundamentales de Docker (1h 30min)

### ¿Qué es Docker?

Docker es una herramienta que permite empaquetar una aplicación y **todas sus dependencias** en una unidad llamada **contenedor**. El contenedor funciona igual en cualquier máquina (tu laptop, el servidor, AWS).

```
Sin Docker:                        Con Docker:
┌──────────────┐                  ┌──────────────────────────────────┐
│  Tu laptop   │                  │  Tu laptop / Servidor / AWS       │
│  Node 18     │                  │  ┌────────────────────────────┐  │
│  Python 3.11 │                  │  │   Container: mi-api        │  │
│  PostgreSQL  │                  │  │   Node 18 + código + deps  │  │
│  Conflictos  │                  │  └────────────────────────────┘  │
│  de versiones│                  │  ┌────────────────────────────┐  │
└──────────────┘                  │  │   Container: python-api    │  │
                                   │  │   Python 3.11 + código     │  │
                                   │  └────────────────────────────┘  │
                                   │  Docker Engine                    │
                                   └──────────────────────────────────┘
```

### Conceptos clave

| Concepto | Descripción | Analogía |
|----------|-------------|----------|
| **Image** | Plantilla de sólo lectura para crear contenedores | Clase en OOP |
| **Container** | Instancia de una imagen en ejecución | Objeto/instancia |
| **Dockerfile** | Instrucciones para construir una imagen | Blueprint |
| **Registry** | Repositorio de imágenes (Docker Hub, ECR) | npm registry |
| **docker-compose** | Herramienta para orquestar múltiples contenedores | Archivo de configuración |
| **Volume** | Almacenamiento persistente fuera del contenedor | Disco duro externo |
| **Network** | Red virtual entre contenedores | LAN virtual |

### Comandos esenciales
```bash
# ── Imágenes ──────────────────────────────────────────────────────────────
docker pull node:18-alpine          # Descargar imagen
docker images                       # Listar imágenes locales
docker rmi <image-id>               # Eliminar imagen

# ── Contenedores ──────────────────────────────────────────────────────────
docker run -d -p 3000:3000 mi-app   # Ejecutar en segundo plano
docker ps                           # Contenedores en ejecución
docker ps -a                        # Todos los contenedores
docker stop <id>                    # Detener
docker rm <id>                      # Eliminar
docker logs <id>                    # Ver logs
docker exec -it <id> sh             # Entrar al contenedor

# ── Build ────────────────────────────────────────────────────────────────
docker build -t mi-app:1.0 .        # Construir imagen desde Dockerfile
docker build -t mi-app:latest .

# ── docker-compose ────────────────────────────────────────────────────────
docker-compose up -d                # Levantar todos los servicios
docker-compose down                 # Detener y eliminar
docker-compose logs -f              # Ver logs en tiempo real
docker-compose ps                   # Estado de los servicios
docker-compose build                # Reconstruir imágenes
```

---

## Ejercicio 2 · Dockerfiles para cada microservicio (1h 30min)

### Dockerfile para `axios-service` (Node.js)

```dockerfile
# 01-axios-api/Dockerfile

# ── Etapa de build ────────────────────────────────────────────────────────
FROM node:18-alpine AS base

WORKDIR /app

# Copiar solo package.json primero (aprovecha caché de Docker)
COPY package*.json ./
RUN npm ci --only=production

# Copiar código fuente
COPY src/ ./src/

# ── Imagen final ──────────────────────────────────────────────────────────
EXPOSE 3001

CMD ["node", "src/server.js"]
```

### Dockerfile para `express-service` (TypeScript)

```dockerfile
# 02-express-api/Dockerfile

FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./
COPY tsconfig.json ./
RUN npm ci

COPY src/ ./src/
RUN npm run build           # Compila TypeScript a JavaScript

# ── Imagen final (más liviana) ────────────────────────────────────────────
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY --from=builder /app/dist ./dist   # Copia solo el JS compilado

EXPOSE 3002

CMD ["node", "dist/index.js"]
```

### Dockerfile para `user-service` (NestJS)

```dockerfile
# user-service/Dockerfile

FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# ── Imagen final ──────────────────────────────────────────────────────────
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY --from=builder /app/dist ./dist

EXPOSE 3003

CMD ["node", "dist/main"]
```

### Dockerfile para `python-api` (FastAPI)

```dockerfile
# 04-python-api/Dockerfile

FROM python:3.11-slim

WORKDIR /app

# Instalar dependencias del sistema necesarias para psycopg2
RUN apt-get update && apt-get install -y \
    gcc \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# Copiar requirements primero (caché de Docker)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copiar código
COPY . .

EXPOSE 3004

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "3004"]
```

### `04-python-api/requirements.txt`
```
fastapi==0.104.1
uvicorn[standard]==0.24.0
sqlalchemy==2.0.23
psycopg2-binary==2.9.9
python-dotenv==1.0.0
pydantic[email]==2.5.2
```

### Dockerfile para `Gastroflow-backend` (NestJS)

```dockerfile
# Gastroflow-backend/Dockerfile

FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY --from=builder /app/dist ./dist

EXPOSE 3000

CMD ["node", "dist/main"]
```

### `.dockerignore` (añadir a todos los proyectos Node.js)
```
node_modules
dist
.env
*.log
.git
coverage
```

---

## Ejercicio 3 · docker-compose.yml (1h 30min)

Crear un `docker-compose.yml` en la raíz del workspace que orqueste **todos los servicios**.

### Estructura de archivos para docker-compose
```
Pruebas/
├── docker-compose.yml          ← aquí
├── 01-axios-api/
│   ├── Dockerfile
│   └── ...
├── 02-express-api/
│   ├── Dockerfile
│   └── ...
├── user-service/
│   ├── Dockerfile
│   └── ...
├── 04-python-api/
│   ├── Dockerfile
│   └── ...
└── Gastroflow-backend/
    ├── Dockerfile
    └── ...
```

### `docker-compose.yml`
```yaml
version: '3.9'

# ── Redes ─────────────────────────────────────────────────────────────────
networks:
  microservices-network:
    driver: bridge

# ── Volúmenes persistentes ─────────────────────────────────────────────────
volumes:
  postgres_sequelize_data:
  postgres_express_data:
  postgres_users_data:
  postgres_python_data:
  postgres_gastroflow_data:

services:

  # ── Bases de datos PostgreSQL ───────────────────────────────────────────

  db-sequelize:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: sequelize_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres123
    volumes:
      - postgres_sequelize_data:/var/lib/postgresql/data
    networks:
      - microservices-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  db-express:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: express_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres123
    volumes:
      - postgres_express_data:/var/lib/postgresql/data
    networks:
      - microservices-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  db-users:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: users_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres123
    volumes:
      - postgres_users_data:/var/lib/postgresql/data
    networks:
      - microservices-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  db-python:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: python_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres123
    volumes:
      - postgres_python_data:/var/lib/postgresql/data
    networks:
      - microservices-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  db-gastroflow:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: gastroflow_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres123
    volumes:
      - postgres_gastroflow_data:/var/lib/postgresql/data
    networks:
      - microservices-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ── Microservicios ─────────────────────────────────────────────────────

  axios-service:
    build:
      context: ./01-axios-api
      dockerfile: Dockerfile
    ports:
      - "3001:3001"
    environment:
      PORT: 3001
      DB_HOST: db-sequelize          # Nombre del servicio en docker-compose
      DB_PORT: 5432
      DB_NAME: sequelize_db
      DB_USER: postgres
      DB_PASSWORD: postgres123
    depends_on:
      db-sequelize:
        condition: service_healthy
    networks:
      - microservices-network
    restart: unless-stopped

  express-service:
    build:
      context: ./02-express-api
      dockerfile: Dockerfile
    ports:
      - "3002:3002"
    environment:
      PORT: 3002
      DB_HOST: db-express
      DB_PORT: 5432
      DB_NAME: express_db
      DB_USER: postgres
      DB_PASSWORD: postgres123
    depends_on:
      db-express:
        condition: service_healthy
    networks:
      - microservices-network
    restart: unless-stopped

  user-service:
    build:
      context: ./user-service
      dockerfile: Dockerfile
    ports:
      - "3003:3003"
    environment:
      PORT: 3003
      DB_HOST: db-users
      DB_PORT: 5432
      DB_NAME: users_db
      DB_USER: postgres
      DB_PASSWORD: postgres123
      JWT_SECRET: super_secreto_cambiar_en_produccion
      JWT_EXPIRES_IN: 7d
    depends_on:
      db-users:
        condition: service_healthy
    networks:
      - microservices-network
    restart: unless-stopped

  python-api:
    build:
      context: ./04-python-api
      dockerfile: Dockerfile
    ports:
      - "3004:3004"
    environment:
      DATABASE_URL: postgresql://postgres:postgres123@db-python:5432/python_db
      PORT: 3004
    depends_on:
      db-python:
        condition: service_healthy
    networks:
      - microservices-network
    restart: unless-stopped

  gastroflow-backend:
    build:
      context: ./Gastroflow-backend
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      PORT: 3000
      DB_HOST: db-gastroflow
      DB_PORT: 5432
      DB_NAME: gastroflow_db
      DB_USER: postgres
      DB_PASSWORD: postgres123
      # URLs de microservicios — usar nombres de servicios de docker-compose
      USER_SERVICE_URL: http://user-service:3003
      AXIOS_SERVICE_URL: http://axios-service:3001
      EXPRESS_SERVICE_URL: http://express-service:3002
      PYTHON_SERVICE_URL: http://python-api:3004
    depends_on:
      db-gastroflow:
        condition: service_healthy
      user-service:
        condition: service_started
      axios-service:
        condition: service_started
      express-service:
        condition: service_started
      python-api:
        condition: service_started
    networks:
      - microservices-network
    restart: unless-stopped
```

> **Punto clave:** Dentro de la red de docker-compose, los servicios se comunican por el **nombre del servicio**, no por `localhost`. Por ejemplo, `user-service:3003` en lugar de `localhost:3003`.

---

## Ejercicio 4 · Ejecutar y probar el entorno completo (0h 30min)

```bash
# Desde la raíz del workspace (donde está el docker-compose.yml)
cd /ruta/al/workspace

# Construir todas las imágenes y levantar los contenedores
docker-compose up --build -d

# Ver el estado de todos los servicios
docker-compose ps

# Ver logs de todos los servicios
docker-compose logs -f

# Ver logs de un servicio específico
docker-compose logs -f gastroflow-backend

# Verificar que todos los servicios responden
curl http://localhost:3000/health
curl http://localhost:3001/
curl http://localhost:3002/
curl http://localhost:3003/
curl http://localhost:3004/
```

### Comandos útiles para debugging
```bash
# Entrar al contenedor de un servicio
docker-compose exec user-service sh
docker-compose exec python-api bash

# Ver variables de entorno de un contenedor
docker-compose exec user-service printenv

# Reiniciar un servicio específico
docker-compose restart user-service

# Reconstruir solo un servicio
docker-compose up --build user-service

# Detener todo y limpiar
docker-compose down
docker-compose down -v    # También elimina los volúmenes (¡borra datos de BD!)
```

---

## Resultado esperado del Día 9
- [ ] Docker instalado y funcionando (`docker --version`)
- [ ] `Dockerfile` creado para cada uno de los 5 microservicios
- [ ] `.dockerignore` en cada proyecto Node.js
- [ ] `docker-compose.yml` raíz con todos los servicios y BDs
- [ ] `docker-compose up --build -d` levanta todo el entorno
- [ ] `curl http://localhost:3000/health` reporta todos los servicios como "ok"

---

## Referencias y Videos

| Tema | Recurso |
|------|---------|
| Docker para principiantes (el mejor recurso) | [Docker Tutorial — TechWorld with Nana](https://www.youtube.com/results?search_query=docker+tutorial+for+beginners+techworld+nana) |
| docker-compose en profundidad | [Docker Compose Tutorial — TechWorld with Nana](https://www.youtube.com/results?search_query=docker+compose+tutorial+techworld+nana) |
| Multi-stage builds en Docker | [Docker Multi-Stage Build Tutorial](https://www.youtube.com/results?search_query=docker+multi+stage+build+tutorial) |
| Dockerizar NestJS | [Docker NestJS Tutorial](https://www.youtube.com/results?search_query=docker+nestjs+application+tutorial) |
| Dockerizar FastAPI | [FastAPI Docker Tutorial](https://www.youtube.com/results?search_query=fastapi+docker+tutorial) |
| Docker docs oficiales | [docs.docker.com](https://docs.docker.com/) |

---

← [Anterior: MICROSERVICIOS](../05-microservices/) · [Volver al plan general](../README.md) · [Siguiente: AWS →](../07-aws/)
