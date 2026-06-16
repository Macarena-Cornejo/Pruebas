# 02 · EXPRESS — API REST con Express.js y TypeORM

## Día 2 · 5 horas

### Objetivo del día
Crear una API REST "Hola Mundo" con **Express.js**, conectarla a **PostgreSQL** usando **TypeORM** (que ya conoces de NestJS) y construir un CRUD básico de saludos para reforzar los conceptos.

> **Dato clave:** TypeORM en Express funciona exactamente igual que en NestJS — las entidades, decoradores y repositorios son idénticos. La diferencia es que en Express configuras todo manualmente, mientras que NestJS lo inyecta automáticamente.

---

## Contenidos

| # | Ejercicio | Tiempo estimado |
|---|-----------|-----------------|
| 1 | Setup del proyecto con TypeScript + Express + TypeORM | 0h 30min |
| 2 | Servidor Express con endpoint "Hola Mundo" | 1h |
| 3 | Configurar TypeORM con PostgreSQL y definir entidad | 1h 30min |
| 4 | CRUD de saludos con Express Router | 1h 30min |
| 5 | Comparativa Express vs NestJS | 0h 30min |

---

## Ejercicio 1 · Setup del proyecto (0h 30min)

### Estructura de carpetas esperada
```
02-express-api/
├── src/
│   ├── index.ts
│   ├── data-source.ts
│   ├── entities/
│   │   └── Saludo.ts
│   └── routes/
│       └── saludo.routes.ts
├── .env
├── tsconfig.json
└── package.json
```

### Instalación de dependencias
```bash
mkdir 02-express-api && cd 02-express-api
npm init -y
npm install express typeorm pg reflect-metadata dotenv
npm install -D typescript ts-node @types/express @types/node nodemon
```

### `tsconfig.json`
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "lib": ["ES2020"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": false,
    "esModuleInterop": true,
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

> ⚠️ `experimentalDecorators` y `emitDecoratorMetadata` son **obligatorios** para que TypeORM funcione.

### `package.json` — scripts
```json
{
  "scripts": {
    "dev": "nodemon --exec ts-node src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js"
  }
}
```

### `.env`
```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=express_db
DB_USER=tu_usuario
DB_PASSWORD=tu_contraseña
PORT=3002
```

---

## Ejercicio 2 · Servidor Express con "Hola Mundo" (1h)

### `src/index.ts`
```typescript
import 'reflect-metadata';
import express, { Request, Response } from 'express';
import dotenv from 'dotenv';

dotenv.config();

const app = express();
const PORT = process.env.PORT || 3002;

app.use(express.json());

// Endpoint raíz — Hola Mundo
app.get('/', (req: Request, res: Response) => {
  res.json({ mensaje: 'Hola Mundo desde Express.js + TypeORM' });
});

app.listen(PORT, () => {
  console.log(`Servidor Express corriendo en http://localhost:${PORT}`);
});

export default app;
```

### Prueba
```bash
npm run dev
curl http://localhost:3002/
# Resultado: {"mensaje":"Hola Mundo desde Express.js + TypeORM"}
```

---

## Ejercicio 3 · Configurar TypeORM con PostgreSQL (1h 30min)

### `src/data-source.ts`
```typescript
import { DataSource } from 'typeorm';
import { Saludo } from './entities/Saludo';
import dotenv from 'dotenv';

dotenv.config();

export const AppDataSource = new DataSource({
  type: 'postgres',
  host: process.env.DB_HOST,
  port: Number(process.env.DB_PORT),
  username: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  synchronize: true,    // Solo para desarrollo — en producción usa migraciones
  logging: false,
  entities: [Saludo],
});
```

### `src/entities/Saludo.ts`
```typescript
import { Entity, PrimaryGeneratedColumn, Column, CreateDateColumn } from 'typeorm';

@Entity('saludos')
export class Saludo {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ type: 'varchar', length: 255 })
  mensaje: string;

  @Column({ type: 'varchar', length: 100, nullable: true })
  autor: string;

  @CreateDateColumn()
  creadoEn: Date;
}
```

### Actualizar `src/index.ts` para inicializar la BD
```typescript
import 'reflect-metadata';
import express from 'express';
import dotenv from 'dotenv';
import { AppDataSource } from './data-source';
import saludoRoutes from './routes/saludo.routes';

dotenv.config();

const app = express();
const PORT = process.env.PORT || 3002;

app.use(express.json());

app.get('/', (req, res) => {
  res.json({ mensaje: 'Hola Mundo desde Express.js + TypeORM' });
});

app.use('/saludos', saludoRoutes);

// Conectar BD y luego iniciar el servidor
AppDataSource.initialize()
  .then(() => {
    console.log('Conexión a PostgreSQL establecida con TypeORM');
    app.listen(PORT, () => {
      console.log(`Servidor Express corriendo en http://localhost:${PORT}`);
    });
  })
  .catch((error) => {
    console.error('Error al conectar a la BD:', error);
    process.exit(1);
  });
```

---

## Ejercicio 4 · CRUD con Express Router (1h 30min)

### `src/routes/saludo.routes.ts`
```typescript
import { Router, Request, Response } from 'express';
import { AppDataSource } from '../data-source';
import { Saludo } from '../entities/Saludo';

const router = Router();
const saludoRepo = () => AppDataSource.getRepository(Saludo);

// GET /saludos — Listar todos
router.get('/', async (req: Request, res: Response) => {
  const saludos = await saludoRepo().find({ order: { creadoEn: 'DESC' } });
  res.json(saludos);
});

// GET /saludos/:id — Obtener por ID
router.get('/:id', async (req: Request, res: Response) => {
  const saludo = await saludoRepo().findOneBy({ id: Number(req.params.id) });
  if (!saludo) {
    res.status(404).json({ error: 'Saludo no encontrado' });
    return;
  }
  res.json(saludo);
});

// POST /saludos — Crear nuevo
router.post('/', async (req: Request, res: Response) => {
  const { mensaje, autor } = req.body;

  if (!mensaje) {
    res.status(400).json({ error: 'El campo "mensaje" es obligatorio' });
    return;
  }

  const saludo = saludoRepo().create({ mensaje, autor });
  const guardado = await saludoRepo().save(saludo);
  res.status(201).json(guardado);
});

// PUT /saludos/:id — Actualizar
router.put('/:id', async (req: Request, res: Response) => {
  const saludo = await saludoRepo().findOneBy({ id: Number(req.params.id) });
  if (!saludo) {
    res.status(404).json({ error: 'Saludo no encontrado' });
    return;
  }
  saludoRepo().merge(saludo, req.body);
  const actualizado = await saludoRepo().save(saludo);
  res.json(actualizado);
});

// DELETE /saludos/:id — Eliminar
router.delete('/:id', async (req: Request, res: Response) => {
  const saludo = await saludoRepo().findOneBy({ id: Number(req.params.id) });
  if (!saludo) {
    res.status(404).json({ error: 'Saludo no encontrado' });
    return;
  }
  await saludoRepo().remove(saludo);
  res.status(204).send();
});

export default router;
```

### Pruebas del CRUD
```bash
# Crear saludo
curl -X POST http://localhost:3002/saludos \
  -H "Content-Type: application/json" \
  -d '{"mensaje": "Hola Mundo", "autor": "Express"}'

# Listar saludos
curl http://localhost:3002/saludos

# Obtener por ID
curl http://localhost:3002/saludos/1

# Actualizar
curl -X PUT http://localhost:3002/saludos/1 \
  -H "Content-Type: application/json" \
  -d '{"mensaje": "Hola Mundo Actualizado"}'

# Eliminar
curl -X DELETE http://localhost:3002/saludos/1
```

---

## Ejercicio 5 · Comparativa Express vs NestJS (0h 30min)

| Característica | Express (bare) | NestJS |
|----------------|---------------|--------|
| Enrutamiento | `app.get()`, `Router()` | `@Controller()`, `@Get()` |
| Inyección de dependencias | Manual / no incluida | Nativa con `@Injectable()` |
| Middleware | `app.use()` | `@UseGuards()`, `@UseInterceptors()` |
| Validación | Manual o `express-validator` | `class-validator` + `ValidationPipe` |
| Documentación API | Manual | `@nestjs/swagger` automático |
| Estructura | Libre | Opinionada (módulos) |
| Curva de aprendizaje | Baja | Media-Alta |
| Casos de uso | APIs simples, microservicios ligeros | Apps empresariales, microservicios |

> **Reflexión:** NestJS es Express bajo el capó. Todo lo que hagas en Express es válido en NestJS, pero NestJS agrega estructura, convenciones y herramientas que escalan mejor.

---

## Resultado esperado del Día 2
- [ ] Servidor Express corriendo en `localhost:3002` con TypeScript
- [ ] Endpoint `GET /` devuelve "Hola Mundo"
- [ ] TypeORM conectado a PostgreSQL y tabla `saludos` creada automáticamente
- [ ] CRUD completo: `GET`, `POST`, `PUT`, `DELETE` en `/saludos`
- [ ] Comprender las diferencias clave entre Express y NestJS

---

## Referencias y Videos

| Tema | Recurso |
|------|---------|
| Express.js crash course | [Traversy Media — Express JS Crash Course](https://www.youtube.com/results?search_query=express+js+crash+course+traversy+media) |
| TypeORM con Express y TypeScript | [TypeORM + Express + TypeScript](https://www.youtube.com/results?search_query=typeorm+express+typescript+tutorial) |
| Express Router y estructura | [Express Router Tutorial](https://www.youtube.com/results?search_query=express+router+rest+api+tutorial) |
| TypeORM - docs oficiales | [typeorm.io/docs](https://typeorm.io/) |
| Express - docs oficiales | [expressjs.com](https://expressjs.com/en/guide/routing.html) |

---

← [Anterior: AXIOS](../01-axios/) · [Volver al plan general](../README.md) · [Siguiente: NEST JS →](../03-nestjs/)
