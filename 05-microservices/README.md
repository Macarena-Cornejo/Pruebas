# 05 · MICROSERVICIOS — Arquitectura y conexión entre servicios

## Día 7 (última 1h) + Día 8 completo · 6 horas

### Objetivo
Entender la arquitectura de microservicios y conectar todos los servicios construidos durante el plan de estudios a la aplicación **Gastroflow-backend**, de manera que cada servicio sea consumido como un microservicio independiente.

---

## Contenidos

### Día 7 · Última hora — Teoría de Microservicios (1h)
| # | Ejercicio | Tiempo estimado |
|---|-----------|-----------------|
| 1 | Conceptos fundamentales de microservicios | 1h |

### Día 8 · Completo — Implementación (5h)
| # | Ejercicio | Tiempo estimado |
|---|-----------|-----------------|
| 2 | Mapa de servicios y puertos | 0h 30min |
| 3 | Conectar Gastroflow → API Node.js (Axios/Sequelize) | 1h 30min |
| 4 | Conectar Gastroflow → API Express (TypeORM) | 1h |
| 5 | Conectar Gastroflow → API Python (FastAPI) | 1h 30min |
| 6 | Health checks y manejo de errores entre servicios | 0h 30min |

---

## Día 7 · Última hora

## Ejercicio 1 · Conceptos de Microservicios (1h)

### ¿Qué es un microservicio?

Un microservicio es una **aplicación pequeña e independiente** que:
- Se encarga de **una sola responsabilidad** (Single Responsibility Principle)
- Tiene su **propia base de datos** o almacenamiento
- Se comunica con otros servicios vía **HTTP/REST**, gRPC, o mensajería (RabbitMQ, Kafka)
- Puede ser **desplegado, escalado y actualizado** de forma independiente

### Monolito vs Microservicios

```
MONOLITO (Gastroflow-backend original):
┌──────────────────────────────────────┐
│           Gastroflow-backend          │
│  ┌─────────────────────────────────┐ │
│  │  Usuarios + Auth                │ │
│  │  Menú                           │ │
│  │  Órdenes                        │ │
│  │  Mesas                          │ │
│  │  Reportes                       │ │
│  └─────────────────────────────────┘ │
│           PostgreSQL único            │
└──────────────────────────────────────┘

MICROSERVICIOS (resultado de este plan):
┌────────────────┐  ┌────────────────┐
│  user-service  │  │  axios-service │
│  NestJS :3003  │  │  Node.js :3001 │
│  users_db      │  │  sequelize_db  │
└────────────────┘  └────────────────┘
         ▲                  ▲
         │ HTTP             │ HTTP
         ▼                  ▼
┌──────────────────────────────────────┐
│         Gastroflow-backend :3000     │
│         (orquestador / API Gateway)  │
└──────────────────────────────────────┘
         │ HTTP             │ HTTP
         ▼                  ▼
┌────────────────┐  ┌────────────────┐
│ express-service│  │  python-api    │
│ Express :3002  │  │  FastAPI :3004 │
│  express_db    │  │  python_db     │
└────────────────┘  └────────────────┘
```

### Patrones de comunicación

| Patrón | Cuándo usarlo | Ejemplo |
|--------|--------------|---------|
| **HTTP REST** (síncrono) | Respuesta inmediata necesaria | Validar usuario antes de crear orden |
| **Mensajería** (asíncrono) | Respuesta no inmediata | Notificación por email al crear orden |
| **Event sourcing** | Auditoría completa | Log de cambios en menú |

> En este plan usamos **HTTP REST** por simplicidad. Para producción se recomienda evaluar RabbitMQ o Kafka para comunicación asíncrona.

### Responsabilidades de cada servicio

| Servicio | Puerto | Responsabilidad | Base de datos |
|----------|--------|-----------------|---------------|
| `Gastroflow-backend` | 3000 | Orquestador: menú, órdenes, mesas | `gastroflow_db` |
| `user-service` (NestJS) | 3003 | Autenticación y usuarios | `users_db` |
| `axios-service` (Node.js) | 3001 | Servicio de notificaciones / datos externos | `sequelize_db` |
| `express-service` (Express) | 3002 | Servicio de auditoría / logs | `express_db` |
| `python-api` (FastAPI) | 3004 | Reportes / analíticas | `python_db` |

---

## Día 8

## Ejercicio 2 · Mapa de servicios y variables de entorno (0h 30min)

### Agregar en el `.env` de Gastroflow-backend
```env
# Servicios
USER_SERVICE_URL=http://localhost:3003
AXIOS_SERVICE_URL=http://localhost:3001
EXPRESS_SERVICE_URL=http://localhost:3002
PYTHON_SERVICE_URL=http://localhost:3004
```

### Crear servicio de configuración de URLs
```typescript
// src/config/services.config.ts (en Gastroflow-backend)
export default () => ({
  services: {
    userService: process.env.USER_SERVICE_URL || 'http://localhost:3003',
    axiosService: process.env.AXIOS_SERVICE_URL || 'http://localhost:3001',
    expressService: process.env.EXPRESS_SERVICE_URL || 'http://localhost:3002',
    pythonService: process.env.PYTHON_SERVICE_URL || 'http://localhost:3004',
  },
});
```

---

## Ejercicio 3 · Conectar Gastroflow → API Node.js (Axios/Sequelize) (1h 30min)

> **Caso de uso:** El axios-service actúa como servicio de consulta de datos externos. Gastroflow lo puede usar para obtener información de APIs de terceros (ej: cotización de ingredientes, clima para sugerencias del día).

### Crear `ExternalDataModule` en Gastroflow-backend
```typescript
// src/external-data/external-data.module.ts
import { Module } from '@nestjs/common';
import { HttpModule } from '@nestjs/axios';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { ExternalDataService } from './external-data.service';
import { ExternalDataController } from './external-data.controller';

@Module({
  imports: [
    HttpModule.registerAsync({
      imports: [ConfigModule],
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        baseURL: config.get('services.axiosService'),
        timeout: 5000,
      }),
    }),
  ],
  providers: [ExternalDataService],
  controllers: [ExternalDataController],
})
export class ExternalDataModule {}
```

### `src/external-data/external-data.service.ts`
```typescript
import { Injectable, ServiceUnavailableException } from '@nestjs/common';
import { HttpService } from '@nestjs/axios';
import { firstValueFrom } from 'rxjs';
import { AxiosError } from 'axios';

@Injectable()
export class ExternalDataService {
  constructor(private readonly httpService: HttpService) {}

  async obtenerSaludos() {
    try {
      const { data } = await firstValueFrom(
        this.httpService.get('/saludos')
      );
      return data;
    } catch (error) {
      if ((error as AxiosError).code === 'ECONNREFUSED') {
        throw new ServiceUnavailableException('axios-service no disponible');
      }
      throw error;
    }
  }

  async obtenerChiste() {
    try {
      const { data } = await firstValueFrom(
        this.httpService.get('/chiste')
      );
      return data;
    } catch (error) {
      throw new ServiceUnavailableException('axios-service no disponible');
    }
  }
}
```

### `src/external-data/external-data.controller.ts`
```typescript
import { Controller, Get, UseGuards } from '@nestjs/common';
import { ExternalDataService } from './external-data.service';
import { JwtAuthGuard } from '../auth/guards/jwt-auth.guard';

@Controller('external')
@UseGuards(JwtAuthGuard)
export class ExternalDataController {
  constructor(private readonly service: ExternalDataService) {}

  @Get('saludos')
  obtenerSaludos() {
    return this.service.obtenerSaludos();
  }

  @Get('chiste')
  obtenerChiste() {
    return this.service.obtenerChiste();
  }
}
```

---

## Ejercicio 4 · Conectar Gastroflow → API Express (TypeORM) (1h)

> **Caso de uso:** El express-service actúa como servicio de auditoría. Cada operación importante en Gastroflow registra un log en el servicio Express.

### `src/audit/audit.service.ts` en Gastroflow-backend
```typescript
import { Injectable } from '@nestjs/common';
import { HttpService } from '@nestjs/axios';
import { firstValueFrom, catchError, of } from 'rxjs';

@Injectable()
export class AuditService {
  constructor(private readonly httpService: HttpService) {}

  async registrarAccion(accion: string, usuario: string, detalle?: string) {
    // Fire and forget — no bloqueamos el flujo principal si el servicio está caído
    firstValueFrom(
      this.httpService.post('/saludos', {
        mensaje: `[AUDIT] ${accion} por ${usuario}: ${detalle ?? ''}`,
        autor: 'gastroflow',
      }).pipe(
        catchError((err) => {
          console.warn('express-service no disponible, log perdido:', err.message);
          return of(null);
        })
      )
    );
  }
}
```

### Agregar módulo de auditoría en Gastroflow
```typescript
// src/audit/audit.module.ts
import { Module } from '@nestjs/common';
import { HttpModule } from '@nestjs/axios';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { AuditService } from './audit.service';

@Module({
  imports: [
    HttpModule.registerAsync({
      imports: [ConfigModule],
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        baseURL: config.get('services.expressService'),
        timeout: 3000,
      }),
    }),
  ],
  providers: [AuditService],
  exports: [AuditService],
})
export class AuditModule {}
```

### Usar AuditService en otro servicio de Gastroflow
```typescript
// Ejemplo de uso en un servicio de órdenes
@Injectable()
export class OrdenesService {
  constructor(private auditService: AuditService) {}

  async crearOrden(dto: CreateOrdenDto, usuario: string) {
    // ... lógica de negocio ...
    const orden = await this.ordenRepo.save(dto);

    // Registrar en auditoría (sin bloquear)
    this.auditService.registrarAccion('CREAR_ORDEN', usuario, `Orden #${orden.id}`);

    return orden;
  }
}
```

---

## Ejercicio 5 · Conectar Gastroflow → API Python (FastAPI) (1h 30min)

> **Caso de uso:** El python-api actúa como servicio de reportes y analíticas. Gastroflow le envía datos para generar estadísticas y reportes.

### `src/reports/reports.service.ts` en Gastroflow-backend
```typescript
import { Injectable, ServiceUnavailableException } from '@nestjs/common';
import { HttpService } from '@nestjs/axios';
import { firstValueFrom } from 'rxjs';
import { AxiosError } from 'axios';

@Injectable()
export class ReportsService {
  constructor(private readonly httpService: HttpService) {}

  async obtenerResumenSaludos() {
    try {
      const { data } = await firstValueFrom(
        this.httpService.get('/saludos')
      );
      return {
        fuente: 'python-api',
        total: data.length,
        datos: data,
      };
    } catch (error) {
      const axiosError = error as AxiosError;
      if (axiosError.code === 'ECONNREFUSED') {
        throw new ServiceUnavailableException('python-api (reportes) no disponible');
      }
      throw error;
    }
  }

  async crearEntradaReporte(datos: { mensaje: string; autor?: string }) {
    const { data } = await firstValueFrom(
      this.httpService.post('/saludos', datos)
    );
    return data;
  }
}
```

### `src/reports/reports.controller.ts`
```typescript
import { Controller, Get, Post, Body, UseGuards } from '@nestjs/common';
import { ReportsService } from './reports.service';
import { JwtAuthGuard } from '../auth/guards/jwt-auth.guard';

@Controller('reports')
@UseGuards(JwtAuthGuard)
export class ReportsController {
  constructor(private readonly reportsService: ReportsService) {}

  @Get('saludos')
  obtenerResumen() {
    return this.reportsService.obtenerResumenSaludos();
  }

  @Post('entrada')
  crearEntrada(@Body() body: { mensaje: string; autor?: string }) {
    return this.reportsService.crearEntradaReporte(body);
  }
}
```

---

## Ejercicio 6 · Health checks entre servicios (0h 30min)

### `src/health/health.controller.ts` en Gastroflow-backend
```typescript
import { Controller, Get } from '@nestjs/common';
import { HttpService } from '@nestjs/axios';
import { ConfigService } from '@nestjs/config';
import { firstValueFrom, timeout, catchError, of } from 'rxjs';

@Controller('health')
export class HealthController {
  constructor(
    private httpService: HttpService,
    private config: ConfigService,
  ) {}

  @Get()
  async verificarServicios() {
    const servicios = [
      { nombre: 'user-service',    url: this.config.get('services.userService') },
      { nombre: 'axios-service',   url: this.config.get('services.axiosService') },
      { nombre: 'express-service', url: this.config.get('services.expressService') },
      { nombre: 'python-api',      url: this.config.get('services.pythonService') },
    ];

    const resultados = await Promise.all(
      servicios.map(async (servicio) => {
        try {
          await firstValueFrom(
            this.httpService.get(servicio.url + '/').pipe(timeout(2000))
          );
          return { ...servicio, estado: 'ok' };
        } catch {
          return { ...servicio, estado: 'caído' };
        }
      })
    );

    const todosBien = resultados.every((s) => s.estado === 'ok');
    return {
      gastroflow: 'ok',
      servicios: resultados,
      resumen: todosBien ? 'todos operativos' : 'algunos servicios caídos',
    };
  }
}
```

### Probar el health check
```bash
# Con todos los servicios levantados
curl http://localhost:3000/health
```

---

## Checklist de integración final

```bash
# Levantar todos los servicios
cd 01-axios-api && node src/server.js &           # :3001
cd 02-express-api && npm run dev &                # :3002
cd user-service && npm run start:dev &            # :3003
cd 04-python-api && uvicorn main:app --port 3004 & # :3004
cd Gastroflow-backend && npm run start:dev        # :3000

# Verificar health
curl http://localhost:3000/health

# Probar proxy de usuarios (Gastroflow → user-service)
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "test@test.com", "password": "password123"}'

# Probar datos externos (Gastroflow → axios-service)
curl http://localhost:3000/external/chiste \
  -H "Authorization: Bearer <token>"

# Probar reportes (Gastroflow → python-api)
curl http://localhost:3000/reports/saludos \
  -H "Authorization: Bearer <token>"
```

---

## Resultado esperado de los Días 7 (1h) y 8 (5h)
- [ ] Comprensión clara de arquitectura monolito vs microservicios
- [ ] Todos los servicios levantados simultáneamente sin conflictos de puerto
- [ ] Gastroflow delega autenticación/usuarios → user-service (:3003)
- [ ] Gastroflow consume datos externos → axios-service (:3001)
- [ ] Gastroflow registra auditoría → express-service (:3002)
- [ ] Gastroflow obtiene reportes → python-api (:3004)
- [ ] Health check `/health` reporta estado de todos los servicios

---

## Referencias y Videos

| Tema | Recurso |
|------|---------|
| Microservicios explicados (conceptos) | [Microservices Explained — TechWorld with Nana](https://www.youtube.com/results?search_query=microservices+explained+techworld+with+nana) |
| Microservicios con NestJS | [NestJS Microservices Tutorial](https://www.youtube.com/results?search_query=nestjs+microservices+tutorial) |
| API Gateway pattern | [API Gateway Pattern Explained](https://www.youtube.com/results?search_query=api+gateway+pattern+microservices) |
| Comunicación entre microservicios HTTP | [Microservices Communication HTTP REST](https://www.youtube.com/results?search_query=microservices+http+communication+tutorial) |
| Docs NestJS HttpModule | [docs.nestjs.com/techniques/http-module](https://docs.nestjs.com/techniques/http-module) |

---

← [Anterior: PYTHON](../04-python/) · [Volver al plan general](../README.md) · [Siguiente: DOCKER →](../06-docker/)
