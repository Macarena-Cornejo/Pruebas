# 07 · AWS — Deploy de microservicios en Amazon Web Services

## Día 10 · 5 horas

### Objetivo del día
Aprender los servicios fundamentales de AWS necesarios para desplegar los microservicios dockerizados, y ejecutar el stack completo en la nube usando **Amazon ECR** (registro de imágenes) + **Amazon ECS con Fargate** (ejecución de contenedores serverless).

> **¿Por qué ECS + Fargate?** Es la forma más directa de pasar de docker-compose local a la nube sin gestionar servidores (EC2). Fargate es "serverless containers": defines cuántos recursos necesitas y AWS se encarga de la infraestructura.

---

## Contenidos

| # | Ejercicio | Tiempo estimado |
|---|-----------|-----------------|
| 1 | Conceptos de AWS y servicios relevantes | 1h |
| 2 | Crear cuenta, configurar AWS CLI e IAM | 0h 30min |
| 3 | Amazon ECR — subir imágenes Docker | 1h |
| 4 | Amazon ECS con Fargate — desplegar un servicio | 1h 30min |
| 5 | RDS PostgreSQL + Variables de entorno seguras (SSM) | 1h |

---

## Ejercicio 1 · Conceptos de AWS (1h)

### Servicios AWS relevantes para este proyecto

| Servicio | Descripción | Analogía local |
|----------|-------------|----------------|
| **ECR** (Elastic Container Registry) | Repositorio privado de imágenes Docker | Docker Hub privado |
| **ECS** (Elastic Container Service) | Ejecuta contenedores en la nube | docker-compose en la nube |
| **Fargate** | Motor serverless para ECS | El "servidor" que gestiona AWS |
| **RDS** | Base de datos gestionada (PostgreSQL) | PostgreSQL local pero en AWS |
| **VPC** | Red virtual privada | docker network pero en AWS |
| **ALB** | Application Load Balancer — distribuye tráfico | Nginx como reverse proxy |
| **IAM** | Gestión de permisos y usuarios | Roles y permisos del sistema |
| **SSM Parameter Store** | Variables de entorno seguras | `.env` encriptado |
| **CloudWatch** | Logs y métricas | `docker-compose logs` |

### Arquitectura objetivo en AWS

```
Internet
    │
    ▼
┌─────────────────────────────────────────────────────────┐
│  Application Load Balancer (ALB)                         │
│  gastroflow.midominio.com                                │
└─────────────────┬───────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────┐
│  VPC — Red privada                                       │
│  ┌──────────────────────────────────────────────────┐   │
│  │  ECS Cluster (Fargate)                           │   │
│  │                                                  │   │
│  │  ┌──────────────┐  ┌──────────────────────────┐  │   │
│  │  │  gastroflow  │  │  user-service             │  │   │
│  │  │  Task :3000  │  │  Task :3003               │  │   │
│  │  └──────────────┘  └──────────────────────────┘  │   │
│  │  ┌──────────────┐  ┌──────────────────────────┐  │   │
│  │  │  axios-svc   │  │  express-svc              │  │   │
│  │  │  Task :3001  │  │  Task :3002               │  │   │
│  │  └──────────────┘  └──────────────────────────┘  │   │
│  │  ┌──────────────┐                               │   │
│  │  │  python-api  │                               │   │
│  │  │  Task :3004  │                               │   │
│  │  └──────────────┘                               │   │
│  └──────────────────────────────────────────────────┘   │
│                                                          │
│  ┌──────────────────────────────────────────────────┐   │
│  │  RDS PostgreSQL (multi-instancia)                │   │
│  └──────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
                          ▲
                    ECR (imágenes)
```

---

## Ejercicio 2 · Configurar AWS CLI e IAM (0h 30min)

### Instalación
```bash
# macOS
brew install awscli

# Verificar
aws --version
```

### Crear usuario IAM con permisos mínimos necesarios
1. Ingresar a [AWS Console](https://console.aws.amazon.com)
2. Ir a **IAM** → **Users** → **Create user**
3. Nombre: `deploy-user`
4. Adjuntar políticas:
   - `AmazonECR_FullAccess`
   - `AmazonECS_FullAccess`
   - `AmazonRDSFullAccess`
   - `AmazonSSMFullAccess`
5. Crear **Access Key** → tipo: `CLI`
6. Guardar `Access Key ID` y `Secret Access Key`

```bash
# Configurar CLI
aws configure
# AWS Access Key ID: <tu-key-id>
# AWS Secret Access Key: <tu-secret>
# Default region name: us-east-1
# Default output format: json

# Verificar configuración
aws sts get-caller-identity
```

---

## Ejercicio 3 · Amazon ECR — Subir imágenes Docker (1h)

ECR es el registro privado de Docker de AWS. Cada microservicio necesita su propio repositorio.

### Crear repositorios en ECR
```bash
# Variables de entorno
AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
AWS_REGION=us-east-1

echo "Account ID: $AWS_ACCOUNT_ID"

# Crear repositorios
aws ecr create-repository --repository-name gastroflow-backend --region $AWS_REGION
aws ecr create-repository --repository-name user-service --region $AWS_REGION
aws ecr create-repository --repository-name axios-service --region $AWS_REGION
aws ecr create-repository --repository-name express-service --region $AWS_REGION
aws ecr create-repository --repository-name python-api --region $AWS_REGION
```

### Script para construir y subir todas las imágenes

Crear `push-to-ecr.sh` en la raíz del workspace:
```bash
#!/bin/bash
set -e

AWS_REGION=us-east-1
AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
ECR_BASE="$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com"

# Login en ECR
aws ecr get-login-password --region $AWS_REGION | \
  docker login --username AWS --password-stdin $ECR_BASE

# Función para construir y subir
build_and_push() {
  local SERVICE=$1
  local CONTEXT=$2

  echo "── Construyendo $SERVICE ──"
  docker build -t $SERVICE:latest $CONTEXT
  docker tag $SERVICE:latest $ECR_BASE/$SERVICE:latest
  docker push $ECR_BASE/$SERVICE:latest
  echo "✓ $SERVICE subido a ECR"
}

# Construir y subir cada servicio
build_and_push "axios-service"       "./01-axios-api"
build_and_push "express-service"     "./02-express-api"
build_and_push "user-service"        "./user-service"
build_and_push "python-api"          "./04-python-api"
build_and_push "gastroflow-backend"  "./Gastroflow-backend"

echo ""
echo "✅ Todas las imágenes subidas a ECR correctamente"
echo "Repositorios: $ECR_BASE"
```

```bash
chmod +x push-to-ecr.sh
./push-to-ecr.sh
```

---

## Ejercicio 4 · ECS con Fargate — Desplegar un servicio (1h 30min)

En este ejercicio desplegamos primero el `user-service` como ejemplo, luego replicamos el proceso para los demás.

### Paso 1 · Crear RDS PostgreSQL para users_db
```bash
# Crear grupo de seguridad para RDS
aws ec2 create-security-group \
  --group-name rds-sg \
  --description "Security group for RDS PostgreSQL"

# Obtener el ID del security group
RDS_SG_ID=$(aws ec2 describe-security-groups \
  --filters Name=group-name,Values=rds-sg \
  --query 'SecurityGroups[0].GroupId' --output text)

# Crear instancia RDS PostgreSQL (free tier)
aws rds create-db-instance \
  --db-instance-identifier microservices-db \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --engine-version 15 \
  --master-username postgres \
  --master-user-password "CambiarEstaContrasena123!" \
  --allocated-storage 20 \
  --publicly-accessible \
  --vpc-security-group-ids $RDS_SG_ID \
  --no-multi-az

# Esperar a que esté disponible (puede tardar ~5 minutos)
aws rds wait db-instance-available --db-instance-identifier microservices-db

# Obtener el endpoint
RDS_ENDPOINT=$(aws rds describe-db-instances \
  --db-instance-identifier microservices-db \
  --query 'DBInstances[0].Endpoint.Address' --output text)

echo "RDS Endpoint: $RDS_ENDPOINT"
```

### Paso 2 · Guardar secrets en SSM Parameter Store
```bash
# Guardar contraseña de BD de forma segura
aws ssm put-parameter \
  --name "/microservices/DB_PASSWORD" \
  --value "CambiarEstaContrasena123!" \
  --type SecureString

aws ssm put-parameter \
  --name "/microservices/JWT_SECRET" \
  --value "jwt_secreto_muy_seguro_para_produccion" \
  --type SecureString
```

### Paso 3 · Crear ECS Cluster
```bash
aws ecs create-cluster --cluster-name microservices-cluster
```

### Paso 4 · Crear Task Definition para user-service

Crear `ecs-task-user-service.json`:
```json
{
  "family": "user-service",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "executionRoleArn": "arn:aws:iam::ACCOUNT_ID:role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name": "user-service",
      "image": "ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/user-service:latest",
      "portMappings": [
        {
          "containerPort": 3003,
          "protocol": "tcp"
        }
      ],
      "environment": [
        { "name": "PORT",      "value": "3003" },
        { "name": "DB_HOST",   "value": "RDS_ENDPOINT_AQUI" },
        { "name": "DB_PORT",   "value": "5432" },
        { "name": "DB_NAME",   "value": "users_db" },
        { "name": "DB_USER",   "value": "postgres" }
      ],
      "secrets": [
        {
          "name": "DB_PASSWORD",
          "valueFrom": "arn:aws:ssm:us-east-1:ACCOUNT_ID:parameter/microservices/DB_PASSWORD"
        },
        {
          "name": "JWT_SECRET",
          "valueFrom": "arn:aws:ssm:us-east-1:ACCOUNT_ID:parameter/microservices/JWT_SECRET"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/user-service",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ]
}
```

```bash
# Crear grupo de logs
aws logs create-log-group --log-group-name /ecs/user-service

# Registrar Task Definition
aws ecs register-task-definition --cli-input-json file://ecs-task-user-service.json

# Crear servicio ECS con Fargate
aws ecs create-service \
  --cluster microservices-cluster \
  --service-name user-service \
  --task-definition user-service \
  --desired-count 1 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[subnet-XXXX],securityGroups=[sg-XXXX],assignPublicIp=ENABLED}"
```

### Verificar el despliegue
```bash
# Ver estado del servicio
aws ecs describe-services \
  --cluster microservices-cluster \
  --services user-service

# Ver logs en CloudWatch
aws logs tail /ecs/user-service --follow
```

---

## Ejercicio 5 · RDS + Variables seguras + Replicar para todos los servicios (1h)

### Script automatizado para desplegar todos los servicios

Crear `deploy-all.sh`:
```bash
#!/bin/bash
set -e

AWS_REGION=us-east-1
AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
CLUSTER=microservices-cluster
RDS_ENDPOINT=$(aws rds describe-db-instances \
  --db-instance-identifier microservices-db \
  --query 'DBInstances[0].Endpoint.Address' --output text)

echo "Desplegando en cluster: $CLUSTER"
echo "RDS Endpoint: $RDS_ENDPOINT"

SERVICES=("axios-service" "express-service" "user-service" "python-api" "gastroflow-backend")

for SERVICE in "${SERVICES[@]}"; do
  echo "── Actualizando $SERVICE ──"
  aws ecs update-service \
    --cluster $CLUSTER \
    --service $SERVICE \
    --force-new-deployment > /dev/null
  echo "✓ $SERVICE actualizado"
done

echo ""
echo "✅ Todos los servicios actualizados"
echo "Verifica el estado en: https://console.aws.amazon.com/ecs"
```

### Flujo completo de deploy (resumen)

```bash
# 1. Hacer cambios en el código
# ...

# 2. Subir nuevas imágenes a ECR
./push-to-ecr.sh

# 3. Forzar nuevo deploy en ECS (descarga la imagen :latest)
./deploy-all.sh

# 4. Monitorear logs
aws logs tail /ecs/gastroflow-backend --follow
```

---

## Comparativa: deploy local vs AWS

| Aspecto | Local (docker-compose) | AWS (ECS + Fargate) |
|---------|------------------------|---------------------|
| Comando inicio | `docker-compose up` | `aws ecs update-service` |
| Redes | docker network | VPC + Security Groups |
| BD | PostgreSQL en container | RDS (managed) |
| Variables de entorno | `.env` local | SSM Parameter Store |
| Logs | `docker-compose logs` | CloudWatch Logs |
| Escalado | Manual | Auto Scaling |
| Disponibilidad | Tu laptop | Alta disponibilidad AWS |
| Costo | $0 (local) | ~$30-50/mes (estimado) |

---

## Limpieza de recursos (para evitar costos)

```bash
# Cuando termines de practicar, eliminar recursos para no generar costos

# Detener servicios ECS
aws ecs update-service --cluster microservices-cluster --service user-service --desired-count 0
# (repetir para cada servicio)

# Eliminar cluster
aws ecs delete-cluster --cluster microservices-cluster

# Eliminar instancia RDS
aws rds delete-db-instance \
  --db-instance-identifier microservices-db \
  --skip-final-snapshot

# Eliminar repositorios ECR
aws ecr delete-repository --repository-name user-service --force
# (repetir para cada repositorio)

echo "Recursos eliminados. Verifica en la consola AWS para confirmar."
```

---

## Alternativas a ECS/Fargate

| Servicio | Cuándo usarlo |
|----------|--------------|
| **Elastic Beanstalk** | Deploy más simple, menos control, bueno para empezar |
| **EKS (Kubernetes)** | Cuando necesitas orquestación avanzada, mayor complejidad |
| **Lambda** | Funciones individuales sin estado, muy cortas en ejecución |
| **App Runner** | Alternativa aún más simple a ECS para contenedores web |
| **Lightsail** | VPS simple de bajo costo, para proyectos pequeños |

> **Recomendación para este nivel:** ECS + Fargate es el balance ideal entre simplicidad y potencia. Si quieres explorar más adelante, Kubernetes (EKS) es el estándar de la industria.

---

## Resultado esperado del Día 10
- [ ] AWS CLI configurado y conectado a tu cuenta
- [ ] Repositorios ECR creados para todos los microservicios
- [ ] Imágenes Docker subidas a ECR
- [ ] RDS PostgreSQL creado y accesible
- [ ] Al menos `user-service` desplegado en ECS con Fargate
- [ ] Logs visibles en CloudWatch
- [ ] Comprensión del flujo: código → Docker → ECR → ECS → Internet

---

## ¡Plan de estudios completado! 🎯

Al terminar el Día 10 has logrado:

| # | Logro |
|---|-------|
| ✅ | API REST con **Node.js + Axios + Sequelize + PostgreSQL** |
| ✅ | API REST con **Express.js + TypeORM + PostgreSQL** |
| ✅ | Microservicio de usuarios **NestJS** integrado a Gastroflow |
| ✅ | API REST con **Python + FastAPI + SQLAlchemy + PostgreSQL** |
| ✅ | Arquitectura de **microservicios** con comunicación HTTP |
| ✅ | Stack completo **dockerizado** con docker-compose |
| ✅ | Microservicios desplegados en **AWS ECS + Fargate + RDS** |

---

## Referencias y Videos

| Tema | Recurso |
|------|---------|
| AWS para principiantes (conceptos) | [AWS Fundamentals — freeCodeCamp](https://www.youtube.com/results?search_query=aws+fundamentals+for+beginners+freecodecamp) |
| ECS + Fargate tutorial | [AWS ECS Fargate Tutorial — TechWorld with Nana](https://www.youtube.com/results?search_query=aws+ecs+fargate+tutorial+techworld+nana) |
| ECR + Docker en AWS | [AWS ECR Docker Push Tutorial](https://www.youtube.com/results?search_query=aws+ecr+docker+push+tutorial) |
| AWS RDS PostgreSQL | [AWS RDS PostgreSQL Setup](https://www.youtube.com/results?search_query=aws+rds+postgresql+setup+tutorial) |
| AWS CLI fundamentals | [AWS CLI Tutorial for Beginners](https://www.youtube.com/results?search_query=aws+cli+tutorial+beginners) |
| Docs AWS ECS | [docs.aws.amazon.com/ecs](https://docs.aws.amazon.com/ecs/latest/developerguide/getting-started-fargate.html) |

---

← [Anterior: DOCKER](../06-docker/) · [Volver al plan general](../README.md)
