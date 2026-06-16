# 03 · NEST JS — Microservicio de Administración de Usuarios

## Días 3 y 4 · 10 horas

### Objetivo de los dos días
Extraer el módulo de **administración de usuarios** de la aplicación [Gastroflow-backend](https://github.com/Macarena-Cornejo/Gastroflow-backend.git) hacia un **microservicio NestJS independiente**, y configurar la comunicación para que Gastroflow-backend delegue todos los requests de usuarios a este nuevo servicio.

---

## Contenidos

### Día 3 · 5 horas
| # | Ejercicio | Tiempo estimado |
|---|-----------|-----------------|
| 1 | Analizar el módulo de usuarios de Gastroflow-backend | 1h 30min |
| 2 | Crear el proyecto NestJS del microservicio de usuarios | 0h 30min |
| 3 | Crear la entidad `User` y sus DTOs | 1h |
| 4 | Implementar módulo, servicio y controlador de usuarios | 2h |

### Día 4 · 5 horas
| # | Ejercicio | Tiempo estimado |
|---|-----------|-----------------|
| 5 | Implementar autenticación JWT en el microservicio | 2h |
| 6 | Configurar comunicación HTTP entre Gastroflow y el microservicio | 2h |
| 7 | Pruebas de integración y ajustes finales | 1h |

---

## Día 3

## Ejercicio 1 · Analizar Gastroflow-backend (1h 30min)

### Pasos de análisis
```bash
git clone https://github.com/Macarena-Cornejo/Gastroflow-backend.git
cd Gastroflow-backend
```

Identificar en el código fuente de Gastroflow:
1. **Entidad User** — campos, relaciones, validaciones
2. **UserModule** — imports, providers, exports
3. **UserService** — métodos: crear, buscar, actualizar, eliminar, login
4. **UserController** — rutas expuestas, decoradores de guards/roles
5. **AuthModule / JWT** — cómo se genera y valida el token
6. **DTOs** — `CreateUserDto`, `UpdateUserDto`, `LoginDto`

### Checklist de análisis
- [ ] ¿Qué campos tiene la entidad `User`? (nombre, email, password, rol, etc.)
- [ ] ¿Qué endpoints expone? (`POST /auth/register`, `POST /auth/login`, `GET /users`, etc.)
- [ ] ¿Qué estrategia JWT usa? (local, jwt, passport)
- [ ] ¿Qué guard protege las rutas? (`JwtAuthGuard`, `RolesGuard`)
- [ ] ¿Cómo hashea las contraseñas? (`bcrypt`)
- [ ] ¿Qué relaciones tiene `User` con otras entidades de Gastroflow?

---

## Ejercicio 2 · Crear el proyecto NestJS (0h 30min)

```bash
npm install -g @nestjs/cli
nest new user-service
cd user-service
npm install @nestjs/typeorm typeorm pg @nestjs/config
npm install @nestjs/jwt @nestjs/passport passport passport-jwt passport-local bcrypt
npm install -D @types/passport-jwt @types/passport-local @types/bcrypt
```

### Estructura esperada del microservicio
```
user-service/
├── src/
│   ├── app.module.ts
│   ├── main.ts
│   ├── users/
│   │   ├── users.module.ts
│   │   ├── users.service.ts
│   │   ├── users.controller.ts
│   │   ├── entities/
│   │   │   └── user.entity.ts
│   │   └── dto/
│   │       ├── create-user.dto.ts
│   │       ├── update-user.dto.ts
│   │       └── login.dto.ts
│   └── auth/
│       ├── auth.module.ts
│       ├── auth.service.ts
│       ├── auth.controller.ts
│       ├── strategies/
│       │   ├── local.strategy.ts
│       │   └── jwt.strategy.ts
│       └── guards/
│           ├── local-auth.guard.ts
│           └── jwt-auth.guard.ts
├── .env
└── package.json
```

### `.env`
```env
PORT=3003
DB_HOST=localhost
DB_PORT=5432
DB_NAME=users_db
DB_USER=tu_usuario
DB_PASSWORD=tu_contraseña
JWT_SECRET=un_secreto_muy_seguro_cambiar_en_produccion
JWT_EXPIRES_IN=7d
```

---

## Ejercicio 3 · Entidad User y DTOs (1h)

### `src/users/entities/user.entity.ts`
```typescript
import {
  Entity, PrimaryGeneratedColumn, Column,
  CreateDateColumn, UpdateDateColumn,
} from 'typeorm';

export enum UserRole {
  ADMIN = 'admin',
  USER = 'user',
}

@Entity('users')
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ type: 'varchar', length: 100 })
  name: string;

  @Column({ type: 'varchar', length: 150, unique: true })
  email: string;

  @Column({ type: 'varchar' })
  password: string;

  @Column({ type: 'enum', enum: UserRole, default: UserRole.USER })
  role: UserRole;

  @Column({ type: 'boolean', default: true })
  isActive: boolean;

  @CreateDateColumn()
  createdAt: Date;

  @UpdateDateColumn()
  updatedAt: Date;
}
```

### `src/users/dto/create-user.dto.ts`
```typescript
import { IsEmail, IsString, MinLength, IsOptional, IsEnum } from 'class-validator';
import { UserRole } from '../entities/user.entity';

export class CreateUserDto {
  @IsString()
  name: string;

  @IsEmail()
  email: string;

  @IsString()
  @MinLength(8)
  password: string;

  @IsOptional()
  @IsEnum(UserRole)
  role?: UserRole;
}
```

### `src/users/dto/login.dto.ts`
```typescript
import { IsEmail, IsString } from 'class-validator';

export class LoginDto {
  @IsEmail()
  email: string;

  @IsString()
  password: string;
}
```

---

## Ejercicio 4 · Módulo, Servicio y Controlador (2h)

### `src/users/users.service.ts`
```typescript
import { Injectable, NotFoundException, ConflictException } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import * as bcrypt from 'bcrypt';
import { User } from './entities/user.entity';
import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';

@Injectable()
export class UsersService {
  constructor(
    @InjectRepository(User)
    private readonly userRepo: Repository<User>,
  ) {}

  async create(dto: CreateUserDto): Promise<Omit<User, 'password'>> {
    const existe = await this.userRepo.findOneBy({ email: dto.email });
    if (existe) throw new ConflictException('El email ya está registrado');

    const hash = await bcrypt.hash(dto.password, 10);
    const user = this.userRepo.create({ ...dto, password: hash });
    const guardado = await this.userRepo.save(user);

    const { password, ...resultado } = guardado;
    return resultado;
  }

  async findAll(): Promise<Omit<User, 'password'>[]> {
    const users = await this.userRepo.find({ where: { isActive: true } });
    return users.map(({ password, ...u }) => u);
  }

  async findOne(id: number): Promise<User> {
    const user = await this.userRepo.findOneBy({ id });
    if (!user) throw new NotFoundException(`Usuario con id ${id} no encontrado`);
    return user;
  }

  async findByEmail(email: string): Promise<User | null> {
    return this.userRepo.findOneBy({ email });
  }

  async update(id: number, dto: UpdateUserDto): Promise<Omit<User, 'password'>> {
    const user = await this.findOne(id);
    if (dto.password) {
      dto.password = await bcrypt.hash(dto.password, 10);
    }
    const actualizado = await this.userRepo.save({ ...user, ...dto });
    const { password, ...resultado } = actualizado;
    return resultado;
  }

  async remove(id: number): Promise<void> {
    const user = await this.findOne(id);
    await this.userRepo.save({ ...user, isActive: false });
  }

  async validatePassword(user: User, password: string): Promise<boolean> {
    return bcrypt.compare(password, user.password);
  }
}
```

### `src/users/users.controller.ts`
```typescript
import {
  Controller, Get, Post, Put, Delete,
  Body, Param, ParseIntPipe, UseGuards,
} from '@nestjs/common';
import { UsersService } from './users.service';
import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';
import { JwtAuthGuard } from '../auth/guards/jwt-auth.guard';

@Controller('users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Post()
  create(@Body() dto: CreateUserDto) {
    return this.usersService.create(dto);
  }

  @UseGuards(JwtAuthGuard)
  @Get()
  findAll() {
    return this.usersService.findAll();
  }

  @UseGuards(JwtAuthGuard)
  @Get(':id')
  findOne(@Param('id', ParseIntPipe) id: number) {
    return this.usersService.findOne(id);
  }

  @UseGuards(JwtAuthGuard)
  @Put(':id')
  update(@Param('id', ParseIntPipe) id: number, @Body() dto: UpdateUserDto) {
    return this.usersService.update(id, dto);
  }

  @UseGuards(JwtAuthGuard)
  @Delete(':id')
  remove(@Param('id', ParseIntPipe) id: number) {
    return this.usersService.remove(id);
  }
}
```

---

## Día 4

## Ejercicio 5 · Autenticación JWT (2h)

### `src/auth/strategies/local.strategy.ts`
```typescript
import { Strategy } from 'passport-local';
import { PassportStrategy } from '@nestjs/passport';
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { AuthService } from '../auth.service';

@Injectable()
export class LocalStrategy extends PassportStrategy(Strategy) {
  constructor(private authService: AuthService) {
    super({ usernameField: 'email' });
  }

  async validate(email: string, password: string) {
    const user = await this.authService.validateUser(email, password);
    if (!user) throw new UnauthorizedException('Credenciales inválidas');
    return user;
  }
}
```

### `src/auth/strategies/jwt.strategy.ts`
```typescript
import { Injectable } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { ExtractJwt, Strategy } from 'passport-jwt';
import { ConfigService } from '@nestjs/config';

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(config: ConfigService) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      secretOrKey: config.get<string>('JWT_SECRET'),
    });
  }

  async validate(payload: { sub: number; email: string; role: string }) {
    return { userId: payload.sub, email: payload.email, role: payload.role };
  }
}
```

### `src/auth/auth.service.ts`
```typescript
import { Injectable } from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';
import { UsersService } from '../users/users.service';
import { User } from '../users/entities/user.entity';

@Injectable()
export class AuthService {
  constructor(
    private usersService: UsersService,
    private jwtService: JwtService,
  ) {}

  async validateUser(email: string, password: string): Promise<Omit<User, 'password'> | null> {
    const user = await this.usersService.findByEmail(email);
    if (!user) return null;
    const valid = await this.usersService.validatePassword(user, password);
    if (!valid) return null;
    const { password: _, ...result } = user;
    return result;
  }

  async login(user: Omit<User, 'password'>) {
    const payload = { sub: user.id, email: user.email, role: user.role };
    return {
      access_token: this.jwtService.sign(payload),
      user,
    };
  }
}
```

### `src/auth/auth.controller.ts`
```typescript
import { Controller, Post, UseGuards, Request, Body } from '@nestjs/common';
import { AuthService } from './auth.service';
import { LocalAuthGuard } from './guards/local-auth.guard';
import { UsersService } from '../users/users.service';
import { CreateUserDto } from '../users/dto/create-user.dto';

@Controller('auth')
export class AuthController {
  constructor(
    private authService: AuthService,
    private usersService: UsersService,
  ) {}

  @Post('register')
  register(@Body() dto: CreateUserDto) {
    return this.usersService.create(dto);
  }

  @UseGuards(LocalAuthGuard)
  @Post('login')
  login(@Request() req) {
    return this.authService.login(req.user);
  }
}
```

---

## Ejercicio 6 · Comunicación entre Gastroflow y el microservicio (2h)

### Estrategia: HTTP Proxy con Axios (en Gastroflow-backend)

El microservicio de usuarios expone sus endpoints REST en `http://localhost:3003`. Gastroflow-backend debe redirigir (proxiar) todos los requests de usuarios hacia este servicio.

### Instalar HttpModule en Gastroflow-backend
```bash
# En el repositorio de Gastroflow-backend
npm install @nestjs/axios axios
```

### Crear `UserProxyModule` en Gastroflow-backend
```typescript
// src/user-proxy/user-proxy.module.ts
import { Module } from '@nestjs/common';
import { HttpModule } from '@nestjs/axios';
import { UserProxyController } from './user-proxy.controller';

@Module({
  imports: [
    HttpModule.register({
      baseURL: process.env.USER_SERVICE_URL || 'http://localhost:3003',
      timeout: 5000,
    }),
  ],
  controllers: [UserProxyController],
})
export class UserProxyModule {}
```

### `src/user-proxy/user-proxy.controller.ts` en Gastroflow-backend
```typescript
import {
  Controller, All, Req, Res, Param,
} from '@nestjs/common';
import { HttpService } from '@nestjs/axios';
import { Request, Response } from 'express';
import { firstValueFrom } from 'rxjs';

@Controller()
export class UserProxyController {
  constructor(private readonly httpService: HttpService) {}

  // Proxy: /users/* → user-service
  @All('users/:path(*)')
  async proxyUsers(
    @Param('path') path: string,
    @Req() req: Request,
    @Res() res: Response,
  ) {
    const url = `/users/${path}`;
    const headers = { ...req.headers, host: undefined };

    const response = await firstValueFrom(
      this.httpService.request({
        method: req.method as any,
        url,
        data: req.body,
        headers,
        params: req.query,
      }),
    );

    res.status(response.status).json(response.data);
  }

  // Proxy: /auth/* → user-service
  @All('auth/:path(*)')
  async proxyAuth(
    @Param('path') path: string,
    @Req() req: Request,
    @Res() res: Response,
  ) {
    const url = `/auth/${path}`;
    const headers = { ...req.headers, host: undefined };

    const response = await firstValueFrom(
      this.httpService.request({
        method: req.method as any,
        url,
        data: req.body,
        headers,
        params: req.query,
      }),
    );

    res.status(response.status).json(response.data);
  }
}
```

### Variables de entorno en Gastroflow-backend
```env
USER_SERVICE_URL=http://localhost:3003
```

---

## Ejercicio 7 · Pruebas de integración (1h)

### Flujo de prueba completo
```bash
# 1. Levantar el microservicio de usuarios
cd user-service && npm run start:dev

# 2. Levantar Gastroflow-backend
cd Gastroflow-backend && npm run start:dev

# 3. Registrar un usuario (desde Gastroflow — proxy al user-service)
curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name": "Test User", "email": "test@test.com", "password": "password123"}'

# 4. Login
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "test@test.com", "password": "password123"}'

# 5. Listar usuarios (con el token obtenido en el login)
curl http://localhost:3000/users \
  -H "Authorization: Bearer <token_del_login>"

# 6. También directamente contra el microservicio
curl -X POST http://localhost:3003/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "test@test.com", "password": "password123"}'
```

---

## Arquitectura resultante

```
┌─────────────────────┐         HTTP Proxy          ┌──────────────────────┐
│  Gastroflow-backend  │  ──── /users/* ───────────► │   user-service       │
│    :3000             │  ──── /auth/*  ───────────► │   :3003              │
│                      │                             │                      │
│  - Menú              │                             │  - POST /auth/login  │
│  - Órdenes           │                             │  - POST /auth/register│
│  - Mesas             │                             │  - GET  /users       │
│  - ...               │                             │  - GET  /users/:id   │
│                      │                             │  - PUT  /users/:id   │
│  PostgreSQL: :5432   │                             │  - DEL  /users/:id   │
│  (gastroflow_db)     │                             │                      │
└─────────────────────┘                             │  PostgreSQL: :5432    │
                                                     │  (users_db)          │
                                                     └──────────────────────┘
```

---

## Resultado esperado de los Días 3 y 4
- [ ] `user-service` corriendo en `localhost:3003` con NestJS
- [ ] CRUD completo de usuarios con TypeORM + PostgreSQL
- [ ] Autenticación JWT funcional (register + login + rutas protegidas)
- [ ] Gastroflow-backend delega `/users/*` y `/auth/*` al microservicio
- [ ] Pruebas de integración completas

---

## Referencias y Videos

| Tema | Recurso |
|------|---------|
| NestJS crash course completo | [NestJS Crash Course — Academind](https://www.youtube.com/results?search_query=nestjs+crash+course+academind) |
| NestJS JWT Authentication | [NestJS JWT Auth Tutorial](https://www.youtube.com/results?search_query=nestjs+jwt+authentication+tutorial) |
| NestJS Microservices con HTTP | [NestJS Microservices HTTP](https://www.youtube.com/results?search_query=nestjs+microservices+http+tutorial) |
| NestJS HttpModule y Axios | [NestJS HttpModule Tutorial](https://www.youtube.com/results?search_query=nestjs+httpmodule+axios+proxy) |
| Docs NestJS - Microservices | [docs.nestjs.com/microservices](https://docs.nestjs.com/microservices/basics) |

---

← [Anterior: EXPRESS](../02-express/) · [Volver al plan general](../README.md) · [Siguiente: PYTHON →](../04-python/)
